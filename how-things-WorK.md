# Data flow

## Markdown processing

- Each file will be extract the entire content as string. 
- Go through marked.js lexer get the lexer result.
- The lexer result themself will be filtered, get only those with checkbox/conditionally true with path filtered rule.
- Those filtered lexer result will be attach with the `Tfile`, we need this as metadata for go back to their old position when needed.
- So this is the data type that is the result of MarkdownProcesser

```typescript
export interface TokenWithFile {
	token: Token,
	file: TFile,
}
```


## Chrono.js timeline extractor.

- Each `Token` in TokenWithfile object will include a text.

-  Which actually a single sentences  if marked.js lexer work - and also a task with checkbox. We pass it to Chrono.js object to  parse it.

- This is raw text, we do some text-sanitized here because we need our sentences clean as normal English sentences for NLP. Some raw text may include emoji which chrono.js impossible to read. 

- We will receive an array of Chrono parsed result. 

- Note that each element in this array will store a time range. So it maybe an empty array if this task didn't contain time that can be parse. 
- No matter we can parse it or not. We will store them in the new form of data. Empty chrono results will store as null object. This form will include origin `rawText`. Which is needed to go back to the position of that task when needed

```typescript
export type SmartGanttParsedResults = {
	parsedResults: ParsedResult[]|null,
	rawText:string

}

export type TimelineExtractorResult = {
	token:Token,
	file:TFile,
	parsedResultsAndRawText: SmartGanttParsedResults,

}
```

## Settings

Settings/Config themself is stored:
- in the code block if inline plot
- in the local storage if sidebar

The datatype of settings will be

```typescript 
export interface SmartGanttSettings {
	pathListFilter: String[],
	todoShowQ: boolean,
	doneShowQ: boolean

}
```



