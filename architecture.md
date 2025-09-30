# Architecture

## System Components
1. **Frontend (React-based web app)**  
   - Loads question dataset (JSON).  
   - Runs adaptive assessment logic in browser.  
   - Provides UI for assessment, practice, and reporting.  

2. **Adaptive Engine**  
   - Implements heuristic difficulty adjustment: correct → +1, wrong → -1.  
   - Uses clamp to ensure difficulty remains between 1 and 5.  

3. **Data Layer**  
   - Questions stored in JSON with fields: id, question_text, options, answer, difficulty, fundamentals.  
   - Each student’s session history captured for reports.  

4. **Report Generator**  
   - Aggregates performance per fundamental.  
   - Provides percentage accuracy and insights.  

