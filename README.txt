Antibiotic Appropriateness using LLMs (Ollama)

What this project does:
This project checks whether a prescribed antibiotic is appropriate or not based on microbiology sensitivity data.

It uses:
1. Clinical data (prescriptions + microbiology + patients)
2.  A simple rule-based system (ground truth)
3.  A locally running LLM (via Ollama)

Then it compares:
LLM prediction vs rule-based answer


How it works (simple flow):
1. Load data  
2. Clean + normalize drug names  
3. Merge datasets  
4. Build patient cases  
5. Label cases (rule-based)  
6. Balance dataset  
7. Send prompt to LLM  
8. Get prediction  
9. Evaluate results


Key idea:
If a prescribed drug matches an antibiotic that is sensitive ("S"):  APPROPRIATE  

Otherwise:  INAPPROPRIATE


LLM Setup:
This project uses:
 	Ollama (runs models locally)
 	Llama3 (default model)

Why local?
1. No API costs  
2. Better for privacy  
3. Easier to run repeatedly  


Files needed:
prescriptions.csv  
microbiologyevents.csv  
patients.csv  


How to run:
1. Start Ollama:
ollama run llama3

2. Run the script:
python your_script.py


Output:
- Case-by-case predictions
- Evaluation metrics (Accuracy, Precision, Recall, F1 Score)
- Saved file: final_results.csv




What can be improved:
- Try different models (Mistral, etc.)
- Use full MIMIC-IV dataset
- Add reasoning from LLM
- Improve drug matching logic


