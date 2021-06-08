# Elasticsearch DSL Cheat Sheet

## QUERIES

<a name="query"/>QUERY => "query":  { [COMPOUND_QUERIES](#compound-queries) | [FULL_TEXT_QUERIES](#full-text-queries) | [JOINING_QUERIES](#joining-queries) | [MATCH_ALL_QUERY](#match-all-query) | [SPAN_QUERIES](#span-queries) | [TERM_LEVEL_QUERIES](#term-level-queries) | [SPECIALIZED_QUERIES](#specialized-queries) | [GEO_QUERIES](#geo-queries)  }

<a name="term-level-queries"/>TERM_LEVEL_QUERIES => [TERM_QUERY](#term-query) | [TERMS_QUERY](#terms-query) | [TERMS_SET_QUERY](#terms-set-query) | [TYPE_QUERY](#type-query) | [WILDCARD_QUERY](#wildcard-query) | [RANGE_QUERY](#range-query) | [REGEXP_QUERY](#regexp-query)  | [EXISTS](#exists) [QUERY](#query) | [FUZZY](#fuzzy) [QUERY](#query) | [IDS](#ids) [QUERY](#query) | [PREFIX](#prefix) [QUERY](#query)

<a name="compound-queries"/>COMPOUND_QUERIES => [BOOLEAN_QUERY](#boolean-query) | [BOOSTING_QUERY](#boosting-query) | [CONSTANT_SCORE_QUERY](#constant-score-query) | [DIS_MAX_QUERY](#dis-max-query) | [FUNCTION_SCORE_QUERY](#function-score-query)

<a name="geo-queries"/>GEO_QUERIES => [GEO_BOUNDING_BOX_QUERY](#geo-bounding-box-query) | [GEO_DISTANCE_QUERY](#geo-distance-query) | [GEO_POLYGON_QUERY](#geo-polygon-query) | [GEO_SHAPE_QUERY](#geo-shape-query) | [SHAPE_QUERY](#shape-query)

<a name="joining-queries"/>JOINING_QUERIES => [NESTED_QUERY](#nested-query) | [HAS_CHILD_QUERY](#has-child-query) | [HAS_PARENT_QUERY](#has-parent-query) | [PARENT_ID_QUERY](#parent-id-query) 

<a name="span-queries"/>SPAN_QUERIES => [SPAN_CONTAINING_QUERY](#span-containing-query) | [FIELD_MASKING_SPAN_QUERY](#field-masking-span-query) | [SPAN_FIRST_QUERY](#span-first-query) | [SPAN_MULTI_QUERY](#span-multi-query) | [SPAN_NEAR_QUERY](#span-near-query) | [SPAN_NOT_QUERY](#span-not-query) | [SPAN_OR_QUERY](#span-or-query) | [SPAN_TERM_QUERY](#span-term-query) | [SPAN_WITHIN_QUERY](#span-within-query)

<a name="specialized-queries"/>SPECIALIZED_QUERIES =>  [DISTANCE_FEATURE_QUERY](#distance-feature-query) | [MORE_LIKE_THIS_QUERY](#more-like-this-query) | [PERCOLATE_QUERY](#percolate-query) | [RANK_FEATURE_QUERY](#rank-feature-query) | [SCRIPT_QUERY](#script-query) | [SCRIPT_SCORE_QUERY](#script-score-query) | [WRAPPER_QUERY](#wrapper-query) | [PINNED_QUERY](#pinned-query)

## COMPOUND_QUERIES [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/compound-queries.html)

## FULL_TEXT_QUERIES [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/full-text-queries.html)

<a name="full-text-queries"/>FULL_TEXT_QUERIES => [INTERVALS_QUERY](#intervals-query) | [MATCH_QUERY](#match-query) | [MATCH_BOOL_PREFIX_QUERY](#match-bool-prefix-query) | [MATCH_PHRASE_QUERY](#match-phrase-query) | [MATCH_PHRASE_PREFIX_QUERY](#match-phrase-prefix-query) | [MULTI_MATCH_QUERY](#multi-match-query) | [COMBINED_FIELDS_QUERY](#combined-fields-query) | [QUERY_STRING_QUERY](#query-string-query) | [SIMPLE_QUERY_STRING_QUERY](#simple-query-string-query) [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/full-text-queries.html)

<a name="intervals-query"/>INTERVALS_QUERY => "intervals": { [FIELD](#field): { [INTERVAL_RULES](#interval-rules)... } } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-intervals-query.html)

<a name="match-query"/>MATCH_QUERY => "match" : { [FIELD](#field): {[QUERY_STRING](#query-string)*, [ANALYZER](#analyzer), [AUTO_GENERATE_SYNONYMS_PHRASE_QUERY](#auto-generate-synonyms-phrase-query), [CUTOFF_FREQUENCY](#cutoff-frequency), [FUZZINESS](#fuzziness), [MAX_EXPANSIONS](#max-expansions), [PREFIX_LENGTH](#prefix-length), [FUZZY_TRANSPOSITIONS](#fuzzy-transpositions), [FUZZY_REWRITE](#fuzzy-rewrite), [LENIENT](#lenient), [OPERATOR](#operator), [MINIMUM_SHOULD_MATCH](#minimum-should-match), [ZERO_TERMS_QUERY](#zero-terms-query) } } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html)

<a name="match-bool-prefix-query"/>MATCH_BOOL_PREFIX_QUERY => [MATCH_BOOL_PREFIX_QUERY_SIMPLE](#match-bool-prefix-query-simple) | [MATCH_BOOL_PREFIX_QUERY_COMPLEX](#match-bool-prefix-query-complex) [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-bool-prefix-query.html)

<a name="match-bool-prefix-query-simple"/>MATCH_BOOL_PREFIX_QUERY_SIMPLE => { "match-bool-prefix": {[FIELD](#field): [STRING](#string)} } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-bool-prefix-query.html)

<a name="match-bool-prefix-query-complex"/>MATCH_BOOL_PREFIX_QUERY_COMPLEX => { "match-bool-prefix : {[FIELD](#field): {[QUERY_STRING](#query-string)* | [MINIMUM_SHOULD_MATCH](#minimum-should-match) | [OPERATOR](#operator) | [FUZZINESS](#fuzziness) | [PREFIX_LENGTH](#prefix-length) | [MAX_EXPANSIONS](#max-expansions) | [FUZZY_TRANSPOSITIONS](#fuzzy-transpositions) } } } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-bool-prefix-query.html)

<a name="match-phrase-query"/>MATCH_PHRASE_QUERY => [MATCH_PHRASE_QUERY_SIMPLE](#match-phrase-query-simple) | [MATCH_BOOL_PREFIX_QUERY_COMPLEX](#match-bool-prefix-query-complex) [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query-phrase.html)

<a name="match-phrase-query-simple"/>MATCH_PHRASE_QUERY_SIMPLE => { "match-phrase": {[FIELD](#field): [STRING](#string)} } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query-phrase.html)

<a name="match-phrase-query-complex"/>MATCH_PHRASE_QUERY_COMPLEX => { "match-phrase" : {[FIELD](#field): {[QUERY_STRING](#query-string)* | [ANALYZER](#analyzer) | [ZERO_TERMS_QUERY](#zero-terms-query) } } } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query-phrase.html)

<a name="match-phrase-prefix-query"/>MATCH_PHRASE_PREFIX_QUERY => {"match-phrase-prefix": { [QUERY_STRING](#query-string)* | [ANALYZER](#analyzer) | [MAX_EXPANSIONS](#max-expansions) | [SLOP](#slop) | [ZERO_TERMS_QUERY](#zero-terms-query) } } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query-phrase-prefix.html)

<a name="combined-fields-query"/>COMBINED_FIELDS_QUERY => { "combined-fields": {[FIELD_LIST](#field-list)* | [QUERY_STRING](#query-string)* | [AUTO_GENERATE_SYNONYMS_PHASE_QUERY](#auto-generate-synonyms-phase-query) | [OPERATOR](#operator) | [MINIMUM_SHOULD_MATCH](#minimum-should-match) | [ZERO_TERMS_QUERY](#zero-terms-query) } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-combined-fields-query.html)

<a name="multi-match-query"/>MULTI_MATCH_QUERY => { "multi-match": [QUERY_STRING](#query-string)* | [MULTI_MATCH_TYPE](#multi-match-type) | [ANALYZER](#analyzer), [BOOST](#boost), [OPERATOR](#operator), [MINIMUM_SHOULD_MATCH](#minimum-should-match), [LENIENT](#lenient), [ZERO_TERMS_QUERY](#zero-terms-query), [AND](#and) [AUTO_GENERATE_SYNONYMS_PHRASE_QUERY](#auto-generate-synonyms-phrase-query) } [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-match-query.html)

<a name="multi-match-type"/>MULTI_MATCH_TYPE => "type": "best-fields" | "most-fields" | "cross-fields" | "phrase" | "phrase-prefix" | "bool-prefix" [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-match-query.html)

<a name="query-string-query"/>QUERY_STRING_QUERY => "query-string": [QUERY_STRING](#query-string)* | [DEFAULT_FIELD](#default-field) | [ALLOW_LEADING_WILDCARD](#allow-leading-wildcard) | [ANALYZE_WILDCARD](#analyze-wildcard) | [ANALYZER](#analyzer) | [AUTO_GENERATE_SYNONYMS_PHRASE_QUERY](#auto-generate-synonyms-phrase-query) | [BOOST](#boost) | [DEFAULT_OPERATOR](#default-operator) | [ENABLE_POSITION_INCREMENTS](#enable-position-increments) | [FIELDS](#fields) | [FUZZINESS](#fuzziness) | [FUZZY_MAX_EXPANSIONS](#fuzzy-max-expansions) | [FUZZY_PREFIX_LENGTH](#fuzzy-prefix-length) | [FUZZY_TRANSPOSITIONS](#fuzzy-transpositions) | [LENIENT](#lenient) | [MAX_DETERMINIZED_STATES](#max-determinized-states) | [MINIMUM_SHOULD_MATCH](#minimum-should-match) | [QUOTE_ANALYZER](#quote-analyzer) | [PHRASE_SLOP](#phrase-slop) | [QUOTE_FIELD_SUFFIX](#quote-field-suffix) | [REWRITE](#rewrite) [TIME_ZONE](#time-zone) [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html)

<a name="simple-query-string-query"/>SIMPLE_QUERY_STRING_QUERY => "simple-query-string": [QUERY_STRING](#query-string)* | [FIELDS](#fields) | [DEFAULT_OPERATOR](#default-operator) | [ALL_FIELDS](#all-fields) | [ANALYZE_WILDCARD](#analyze-wildcard) | [ANALYZER](#analyzer) | [AUTO_GENERATE_SYNONYMS_PHRASE_QUERY](#auto-generate-synonyms-phrase-query) | [FLAGS](#flags) | [FUZZY_MAX_EXPANSIONS](#fuzzy-max-expansions) | [FUZZY_PREFIX_LENGTH](#fuzzy-prefix-length) | [FUZZY_TRANSPOSITIONS](#fuzzy-transpositions) | [LENIENT](#lenient) | [MINIMUM_SHOULD_MATCH](#minimum-should-match) | [QUOTE_FIELD_SUFFIX](#quote-field-suffix) [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-simple-query-string-query.html)

<a name="common-terms-query"/>COMMON_TERMS_QUERY => "common": {FIELD: {[QUERY_STRING](#query-string)* | CUTOFF_FREQUENCY | LOW_FREQ_OPERATOR | MINIMUM_SHOULD_MATCH [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-common-terms-query.html)

## INTERVAL_RULES

<a name="interval-rules"/>INTERVAL_RULES => [MATCH_RULE](#match-rule) | [PREFIX_RULE](#prefix-rule) | [WILDCARD_RULE](#wildcard-rule) | [FUZZY_RULE](#fuzzy-rule) | [ALL_OF_RULE](#all-of-rule) | [ANY_OF_RULE](#any-of-rule)

<a name="match-rule"/>MATCH_RULE => "match": { [QUERY_STRING](#query-string)*, [MAX_GAPS](#max-gaps), [ORDERED](#ordered), [ANALYZER](#analyzer), [FILTER](#filter), [USE_FIELD](#use-field) }

<a name="prefix-rule"/>PREFIX_RULE => "prefix": { [ANALYZER](#analyzer), [USE_FIELD](#use-field) }

<a name="wildcard-rule"/>WILDCARD_RULE => "wildcard": { [PATTERN](#pattern)*, [ANALYZER](#analyzer), [USE_FIELD](#use-field) }

<a name="fuzzy-rule"/>FUZZY_RULE => "fuzzy": { [TERM](#term)*, [PREFIX_LENGTH](#prefix-length), [TRANSPOSITIONS](#transpositions), [FUZZINESS](#fuzziness), [ANALYZER](#analyzer), [USE_FIELD](#use-field) }

<a name="all-of-rule"/>ALL_OF_RULE => "all-of": { [INTERVAL_LIST](#interval-list)*, [MAX_GAPS](#max-gaps), [ORDERED](#ordered), [FILTER](#filter) }

<a name="any-of-rule"/>ANY_OF_RULE => "any-of: { [INTERVAL_LIST](#interval-list)*, [FILTER](#filter) }

<a name="filter-rule"/>FILTER_RULE => "filter": { [AFTER](#after), [BEFORE](#before), [CONTAINED_BY](#contained-by), [CONTAINING](#containing), [NOT_CONTAINED_BY](#not-contained-by), [NOT_CONTAINING](#not-containing), [NOT_OVERLAPPING](#not-overlapping), [OVERLAPPING](#overlapping), [SCRIPT](#script) }

## SEARCH TERMS

<a name="analyzer"/>ANALYZER => "analyzer": ????

<a name="auto"/>AUTO => "auto:low:high" (0...low must match exactly, low...high [O](#o)ne edit allowed, >high [T](#t)wo edits allowed)

<a name="auto-generate-synonyms-phase-query"/>AUTO_GENERATE_SYNONYMS_PHASE_QUERY => "auto-generate-synonyms-phrase-query" : [BOOLEAN](#boolean)

<a name="cutoff-frequency"/>CUTOFF_FREQUENCY: "cutoff-frequency": [FLOAT](#float)

<a name="field"/>FIELD: STRING - field name in the original document

<a name="field-list"/>FIELD_LIST: "fields": [ [FIELD_SEARCH_STRING](#field-search-string)... ]

<a name="field-search-string"/>FIELD_SEARCH_STRING: [STRING](#string)(plus wildcards and ^boost)

<a name="fuzziness"/>FUZZINESS => "fuzziness": [STRING](#string) (0,1,2,[AUTO](#auto))

<a name="fuzzy-rewrite"/>FUZZY_REWRITE => "fuzzy-rewrite": [STRING](#string)

<a name="fuzzy-transpositions"/>FUZZY_TRANSPOSITIONS => "fuzzy-transpositions": [BOOLEAN](#boolean)

<a name="interval-list"/>INTERVAL_LIST => "intervals": [ [MATCH_RULE](#match-rule) | [PREFIX_RULE](#prefix-rule) | [WILDCARD_RULE](#wildcard-rule) | [FUZZY_RULE](#fuzzy-rule) | [ALL_OF_RULE](#all-of-rule) | [ANYOF_RULE](#anyof-rule) ... ]

<a name="lenient"/>LENIENT => "lenient": [BOOLEAN](#boolean)

<a name="max-expansions"/>MAX_EXPANSIONS => "max-expansions": [INT](#int)

<a name="max-gaps"/>MAX_GAPS => "max-gaps": [INT](#int)

<a name="minimum-should-match"/>MINIMUM_SHOULD_MATCH => "minimum-should-match": [INT](#int) | [NEG_INT](#neg-int) | [PERCENT](#percent) | [NEG_PERCENT](#neg-percent) | [COMBO](#combo) | [MULTI_COMBO](#multi-combo) 

<a name="combo"/>COMBO => [INT](#int) "<" [PERCENT](#percent)

<a name="multi-combo"/>MULTI_COMBO => "combo [COMBO](#combo) ... "

<a name="operator"/>OPERATOR => "or" | "and"

<a name="ordered"/>ORDERED => "ordered": [BOOLEAN](#boolean)

<a name="pattern"/>PATTERN => "pattern": [PATTERN_STRING](#pattern-string)

<a name="prefix-length"/>PREFIX_LENGTH => "prefix-length": [INT](#int)

<a name="query-string"/>QUERY_STRING => "query": Text, number, boolean value or date to match against [FIELD](#field) [(ES^)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax)

<a name="rewrite-parameter"/>REWRITE_PARAMETER => "constant-score" | "constant-score-boolean" | "scoring-boolean" | "top-terms-blended-freqs-[N](#n)" | "top-terms-boost-[N](#n)" | "top-terms-[N](#n)" | 

<a name="slop"/>SLOP => [INT](#int) (0)

<a name="term"/>TERM => "term": [STRING](#string)

<a name="transpositions"/>TRANSPOSITIONS => "transpositions": [BOOLEAN](#boolean)

<a name="use-field"/>USE_FIELD => "use-field": [STRING](#string)

<a name="zero-terms-query"/>ZERO_TERMS_QUERY => "zero-terms-query": "none" | "all" | 