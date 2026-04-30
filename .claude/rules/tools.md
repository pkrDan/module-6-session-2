# Tools

Run from project root:
```
cellori pull      # Extract current Excel state to files
cellori validate  # Check edits without applying
cellori push      # Apply .rhub edits to Excel
cellori status    # Get the status of the system
cellori save      # Save the spreadsheet
```

Push validates first, then pulls updated state on success.

The CLI comment returned from "cellori push" refers to additional modifications made by the excel service, not sheets being edited on push.

If you receive "Error: Model validation failed" after running "cellori push", immediately feed the error back to the user. You will not be able to fix any validation issues yourself.
