# Implementation

## Steps
1. Built prototype as a static web app (HTML + React + Babel via CDN).  
2. Loaded sample dataset into global `window.__QUESTION_BANK__`.  
3. Created adaptive flow:  
   - Start at level 2.  
   - Adjust up/down depending on correctness.  
   - Select questions matching difficulty.  

4. Diagnostic Report:  
   - Compute accuracy by fundamental.  
   - Display results in a clean table.  

5. Practice Mode:  
   - User can directly practice at fixed difficulty.  

6. Exportable report:  
   - Session history export as JSON.  

