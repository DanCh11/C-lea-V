# User Experience Layer

## Use-Case I
- User enters the service
- Clicks "upload CV as PDF". The file can be only PDF format 
- Pastes the link from the job post
- A modifiable CV copy appears with remarks

## Use-Case II
- File is uploaded
- It is scanned with `Apache Tika` for text parsing
- If `Apache Tika` couldn't parse the text fully, an LLM is used as a fallback alternative
- The file analysis if performed by LLM using `langchain4j`
- The content is highlighted based on 3 criteria
- A copy is generated 
- Below the copy a match percentage shows the compatibility of candidate and position

## Use-Case III
- User clicks on highlighted text
- The description with reason and suggested changes will pop up
- User edits the text directly in the service
- He clicks `[Save]` button, or presses `Alt+S` to save the changes
- A new scan is triggered with saved changes

## Use-Case IV
- Once the changes are completed user can click `[Export]`
- The edited copy converts to PDF
- User chooses the save location