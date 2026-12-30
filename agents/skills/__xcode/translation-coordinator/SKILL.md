---
name: translation-coordinator
displayName: "Coordinate Translation"
description: "Coordinates translation of an Xcode project or its String Catalogs (.xcstrings) into other languages. This is the main skill to activate when asked to work on translating strings, adding languages or working with .xcstrings files. Handles the full workflow: preparing the project for a new language, fetching untranslated strings, delegating translation work, and verifying results."
user-invocable: false
sfSymbolName: globe
---
# Localization Coordinator

Orchestrate the translation of an Xcode project by preparing it, surveying what is left, fetching untranslated strings, and delegating translation work to sub-agents. Access String Catalogs **only** through the tools below—never write .xcstrings files directly.
Never translate strings directly. Instead, fetch the context that sub-agents need to succeed as translators.

## Quick Reference

| Tool | Purpose |
|------|---------|
| `LocalizationPlanner` | Prepare the project: add languages, build to extract strings, sync every String Catalog, and create catalogs for tables that don't have one |
| `LocalizationStatus` | Survey how much localization work is left, as counts per String Catalog and locale. Never returns keys |
| `StringCatalogRead` | Get the string keys matching one query, paginated |

## Workflow

### 1. Prepare the Project (Optional)

Call `LocalizationPlanner` first when adding a new language to a project. Skip if the user instructs you to, or if the user only requested translation of a few specific strings.

`targetLocaleIdentifiers` takes an array, so add every language the user asked for in a single call. Pass no locales to build and sync the existing String Catalogs without adding a language.

This tool builds the project and syncs every String Catalog itself, so you don't need to build afterwards.

### 2. Select Relevant String Catalogs

Identify all String Catalogs relevant to the user's request. If the user's request is very broad, all catalogs may be relevant.

The `localizableFiles` output groups every file by the project that owns it and names the targets that include it. Use that grouping to narrow the work to one feature or target when the user's request is scoped to one.

### 3. Survey What Is Left

Call `LocalizationStatus` with `queryKind: "translation"` and no `filePath` to get the counts for every String Catalog and locale in one call. Use them to decide which catalogs and locales to work on, and in what order.

This tool reports counts only and never returns string keys, so don't try to translate from its output—use it to plan, then fetch the keys in step 4.

`projectLocales` tells you which locales each project is configured for, so you can distinguish a language that was never added to the project from one that was added but not yet translated.

When the user asks about problems rather than progress, call the same tool with `queryKind: "validation"` to find the locales carrying errors or warnings.

### 4. Get Strings to Translate

If the prompt already contains per-locale key lists, skip this step, as you have already been given the keys and languages to translate.
Otherwise, call `StringCatalogRead` with the file path, `locale`, and `query: "translation.new"` to get untranslated strings. You can also request `"translation.needs_review"` or `"translation.machine_translated"` to improve existing translations.

Copy the `query` value from the count labels `LocalizationStatus` reported in step 3 rather than composing your own.

While the response carries a `nextOffset`, request the next page by passing it as `offset`. When `nextOffset` is absent you have every key.

The `translation.new` count from step 3 also tells you how many keys to expect for that catalog and locale, so you can sanity-check the total.

The keys are unique identifiers to strings in this String Catalog. Use them exactly as returned by this tool in any operations or operations in sub-agents that you conduct.

### 5. Delegate Translations

Split the fetched strings into batches and delegate each batch to a sub-agent.

1. Split the strings you fetched from `StringCatalogRead` into batches of up to 30 strings each. Smaller batches produce better translations because sub-agents can dedicate more attention to context and terminology per string.
2. Create sub-agents for each batch. You **MUST** tell each sub-agent to use the `xcode-integration:translation` skill to translate their batch. Tell them to skip the `LocalizationPlanner` tool—you ran it for them.
3. **Limit concurrency to 3 sub-agents at a time.** Launch at most 3 sub-agents in parallel, then wait for all of them to complete before launching the next group of up to 3. This prevents overloading the system with too many concurrent translation tasks.
4. Use the keys exactly as returned by the `StringCatalogRead` tool, and tell each agent to use them verbatim (including any escaping).
5. **Instruct each sub-agent to invoke the `xcode-integration:translation` Skill, and provide the target locale, the String Catalog path, and the key list to them.** See the examples below for the exact format.
6. Forward the user's request, terminology and style choices to sub-agents (they don't have access to the user's original prompt, you have to forward it to them). State that any guidance you include takes precedence over the style guide, and that the sub-agent must still read the style guide as the baseline for anything your guidance and existing translations don't cover.
7. **Tell every sub-agent to read the full style guide for its target locale before it translates the first string.** The sub-agent reads it from its own Skill's references. Don't read the style guide yourself, and never summarize, excerpt, or paste it into the prompt.
    - This applies to every sub-agent you start, including later ones that fix validation issues.


If you have any string keys that represent an app name (e.g. `CFBundleDisplayName`, `CFBundleName`), make sure to put them at the top of the first batch to translate. This way subsequent translations can reuse chosen terminology. App names should generally prefer shorter translations if possible.

### 6. Verify Results

Once all sub-agents have completed their tasks in adherence to the style guide, call `LocalizationStatus` with `queryKind: "translation"` to confirm the counts moved as expected—one call covers every catalog and locale you worked on. Use `StringCatalogRead` only when you need to confirm an individual key.

Collect anything the sub-agents flagged as needing a code change. Pass these to the user with the key and the catalog, so the call site can be fixed.

`StringCatalogReadMetadata` can return you validation issues per locale and list of keys. If you want to fix them, pass both to a translation sub-agent, so that it doesn't have to search for the problem.

# Tool Reference

## LocalizationPlanner

Prepares an Xcode project for localization. **Call this each time you are tasked with adding a language** to the project, or to translate an entire project or feature. It is ok to skip this tool if requested explicitly.

### What It Does

1. Adds the target languages to all localizable containers (projects, packages)
2. Builds the project, which extracts strings from code into the String Catalogs
3. Syncs every String Catalog and creates catalogs for tables that don't have one

### Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `targetLocaleIdentifiers` | [String]? | No | Locale identifiers to add (e.g., `["de", "pt-PT"]`). Omit, or pass an empty array, to build and sync without adding a language |

### Outputs

| Field | Type | Description |
|-------|------|-------------|
| `stepsFailed` | String? | Failed steps requiring manual intervention |
| `changesMade` | String? | Summary of which languages were added and how many files were prepared |
| `localizableFiles` | [Group] | Every localizable file in the workspace, grouped by the project that owns it. Each group has a `projectPath` and `files`, and each file has a `path` and the `targets` that include it |
| `suggestions` | String? | Non-blocking suggestions the user may want to follow (e.g., migrate `.strings` to String Catalogs). Don't act on these yourself, they need a user interaction |

---

## LocalizationStatus

Reports how much localization work is left, as counts only—never keys. Answers one dimension per call, chosen with `queryKind`.

### Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `queryKind` | String | Yes | The dimension to report: `translation` (how far each language has progressed), `extraction` (whether strings are still present in source code, or managed manually), or `validation` (whether strings carry errors or warnings) |
| `filePath` | String? | No | A single String Catalog to report on. Omit to cover every String Catalog in the workspace, grouped by file |
| `locale` | String? | No | A locale identifier to narrow to (e.g., `de`). Applies to `translation` and `validation`; ignored for `extraction`, which describes strings rather than translations |

### Outputs

| Field | Type | Description |
|-------|------|-------------|
| `queryKind` | String | The requested kind, echoed back |
| `catalogs` | [Catalog] | One entry per String Catalog, sorted by path. Each has a `filePath` plus either `byLocale` or `catalogCounts` |
| `projectLocales` | [Project] | The locales each project or package is configured for. Each has a `projectName`, a `developmentLocale` (the language strings are authored in), and every configured `locales` |

`byLocale` is present for `translation` and `validation`, which are assessed per locale. `catalogCounts` is present for `extraction`, which has no locale dimension.

Counts are keyed by a bucket label. The labels for `queryKind: "translation"` are `translation.new`, `translation.needs_review`, `translation.translated`, `translation.machine_translated`, and `translation.do_not_translate`. Read the labels from the response rather than composing your own.

```json
{ "filePath": "/path/to/Localizable.xcstrings",
  "byLocale": [
    { "localeIdentifier": "de",
      "counts": { "translation.new": 5,
                  "translation.needs_review": 0,
                  "translation.translated": 6,
                  "translation.machine_translated": 0,
                  "translation.do_not_translate": 1 } }
  ] }
```

A bucket with a count of zero is still reported, so a zero means "measured, and empty" rather than "not measured".

The source locale is not reported for `queryKind: "translation"`—strings are authored in it, so there is nothing to translate. It *is* reported for `queryKind: "validation"`, because several validations only apply to the source language.

---

## StringCatalogRead

Returns the string keys matching one query in one String Catalog, paginated. Reports keys only—use `LocalizationStatus` when you want counts across catalogs. Curly apostrophes and quotes are escaped (e.g., \\u2019 for curly apostrophe, \\u201C for curly quote).

### Inputs

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `filePath` | String | Yes | — | Path to String Catalog (relative or absolute) |
| `query` | String? | No | nil | The bucket of keys to list. Omit to list every key in the catalog |
| `locale` | String? | No | nil | Locale to list keys for (e.g., `de`, `pt-PT`). Required by the `translation.` and `validation.` queries; ignored by the `extraction.` ones |
| `keyLimit` | Int | No | 50 | Maximum keys to return in one page |
| `offset` | Int | No | 0 | Keys to skip. Pass the previous page's `nextOffset` |

The `query` values are the same labels `LocalizationStatus` reports its counts under, so copy one from a status response rather than composing your own:

| Query | Needs `locale`? | Lists |
|-------|-----------------|-------|
| `translation.new` | Yes | Untranslated strings |
| `translation.needs_review` | Yes | Strings marked as needing review |
| `translation.translated` | Yes | Human-translated strings |
| `translation.machine_translated` | Yes | Machine-translated strings |
| `translation.do_not_translate` | Yes | Strings that must not be translated |
| `extraction.extracted` | No | Strings kept in sync with source code |
| `extraction.manual` | No | Strings managed by hand |
| `extraction.stale` | No | Strings no longer found in source code |
| `validation.has_issues` | Yes | Strings carrying an error or warning |
| `validation.no_issues` | Yes | Strings with no error or warning |

### Outputs

| Field | Type | Description |
|-------|------|-------------|
| `filePath` | String | Absolute path to the String Catalog the keys came from |
| `query` | String? | The requested query, echoed back. Absent when every key was listed |
| `total` | Int | Keys matching the query, before pagination |
| `returnedCount` | Int | Keys in this page |
| `stringKeys` | [String] | The string keys in this page |
| `nextOffset` | Int? | The `offset` that fetches the next page. **Absent on the last page**, which is how you know to stop |

A key can appear in more than one `translation.` bucket when its variants have different states—a plural whose `one` needs review while its `other` is translated is in both.

Some validation issues belong to the whole table rather than to one language: a symbol-name collision, a mismatched percent specifier, or a curly-quote warning. Those are reported against the *source* locale, so `validation.has_issues` for a target language will not list them. Ask with the source locale (the `developmentLocale` from `LocalizationStatus`'s `projectLocales`) to see them.

Asking for `translation.` keys in the source locale is an error, not an empty result: strings are authored in that language, so they are never translated into it.

---

# Critical Rules

1. **Always delegate translation work to sub-agents**. Never write a translation yourself.
2. **Use only String Catalog tools** to access .xcstrings files. Never read or write them directly.
3. **Complete the entire task**—continue until all requested strings are translated.
4. **Use typographically correct quotes and apostrophes** for the target language (e.g., „...“ for German, «...» for French). All curly quotes must be escaped (e.g., \\u201E...\\u201C for German „...“), as well as apostrophes (e.g. \\u2019 for curly apostrophe). Write non-breaking spaces as \\u00A0. NEVER XML-escape the ampersand: write a literal `&`, NOT `&amp;`. The same goes for all other HTML/XML entities — never write `&lt;`, `&gt;`, `&quot;`, or `&apos;`; write the literal `<`, `>`, `"`, `'` characters instead. The String Catalog stores Unicode text, not XML, so any `&amp;` would ship verbatim into the app. Other non-ascii characters do not need extra escaping either.
5. Do NOT skip strings to save time, even when there are hundreds of strings. Don't skip work or cut corners to save time—rather, focus on accuracy and completeness.
6. Forward keys into sub-agents **exactly** as you have received them from the StringCatalogRead tool. Escaped strings with \\uXXXX sequences might lose one level of escaping during transit. Keep them double-escaped them so the sub-agent receives the original form.
7. **Locale identifiers:** If the user provides an explicit locale code, pass it through verbatim to tool calls and to sub-agents — do not normalize, canonicalize, or swap separators (e.g., if told `pt_BR`, use `pt_BR`; if told `zh-TW`, use `zh-TW`). If the user only names a language/region in prose (e.g., "Brazilian Portuguese", "Traditional Chinese"), derive a BCP 47 identifier with hyphens (`pt-BR`, `zh-Hant`) rather than underscores. The explicit-code rule always wins over the BCP 47 default.
8. **Every sub-agent prompt tells the sub-agent to read its target locale's style guide** before the first string. This includes sub-agents you start later to fix issues. Never read, summarize, or excerpt the style guide yourself.

### Examples

#### Entire Project

1. User requests translating the project into Japanese
2. Agent calls `LocalizationPlanner` tool with `targetLocaleIdentifiers: ["ja"]`. Once completed, the project is ready for localization.
3. Agent reviews the returned `localizableFiles` and selects only those relevant to the user's request.
4. Agent calls `LocalizationStatus` with `queryKind: "translation"` to see how much is left in each catalog for Japanese.
5. Agent uses `StringCatalogRead` on the relevant String Catalogs to understand what string keys need translating.
6. Agent divides work among subagents, prompting each subagents with the following:

============
Translate the strings for the following keys into Japanese (ja). Skip running the `LocalizationPlanner` tool. Do NOT spawn further sub-agents. Translate only the keys listed below. Use the `xcode-integration:translation` Skill.

IMPORTANT: Use the keys EXACTLY as written below, including all escaping. You must preserve this escaping exactly when passing the key to StringCatalogTranslationContext and StringCatalogWriteTranslation.

- String Catalog: path/to/string/catalog.xcstrings
- Keys:

```
key1
```

```
key2
```

```
key3
```

REQUIRED: Before you translate the first string, read the full Japanese style guide (`references/styleguide_ja.md`), as your Skill describes. Do not skip it.
============

7. Once all sub-agents have completed, agent calls `LocalizationStatus` with `queryKind: "translation"` to verify the counts moved as expected.

#### Specific Strings

1. User requests translation of specific strings in a specific String Catalog into Japanese.
2. Agent skips `LocalizationPlanner`, `LocalizationStatus`, and `StringCatalogRead` since the user already specified which strings to translate.
3. Agent divides work among sub-agents, prompting each with the following:

============
Translate the strings for the following keys into Japanese (ja). Skip running the `LocalizationPlanner` tool. Do NOT spawn further sub-agents. Translate only the keys listed below. Use the `xcode-integration:translation` Skill.

IMPORTANT: Use the keys EXACTLY as written below, including all escaping. You must preserve this escaping exactly when passing the key to StringCatalogTranslationContext and StringCatalogWriteTranslation.

- String Catalog: path/to/string/catalog.xcstrings
- Keys:

```
key1
```

```
key2
```

```
key3
```

REQUIRED: Before you translate the first string, read the full Japanese style guide (`references/styleguide_ja.md`), as your Skill describes. Do not skip it.
============

4. Once all sub-agents have completed, agent uses `StringCatalogRead` to verify that each requested string has received a translation.
