## data flow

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


## 