# AI assistance and authorship


## Contributions

Authorship and assistance |

| Original collection workflow and collect month |I was the primary author of collect month and the original checks with ChatGpt providing guidance but not code. Utilizing the previous manual processes for January-February I created collect months.

| Original process_month automation | ChatGPT assisted with implementing process_month, which included using my collector, parsing dates, calculating closure hours, checking duplicate IDs and missing closure dates, excluding negative durations, and saving the cleaned monthly data and summary checks. This automation was used for April–December after the January–March development and checks. 

| Column documentation | ChatGPT generated the column descriptions and supporting documentation in `data/data_dictionary.md`, `data/category_inventory.csv`, and `data/schema_profile.csv`. Definitions were informed by NYC Open Data field metadata; counts were computed from the saved dataset. The AI tool is credited for the wording and compilation, and NYC Open Data remains the underlying data/metadata source. 

| Determining XGBoost Model implementation | ChatGPT helped me weigh the pros and cons of using XGBoost as a model for this specific dataset and offered alternative models that I considered and used, as well as walked me through the code base in different states and answered syntax questions. While I wrote the original implementation and manually built logic and an algorithm for the `src/models_xgboost.ipynb`, ChatGPT gave me advice on how to adapt the DATA 1030 lecture notes to a unique implementation for the project and how to improve the initial design I had by having it act as a code reviewer and debugger. I used ChatGPT to help me shrink the number of parameters I used in GridSearchCV in order to reduce the exploding number of fits and models that would need to be trained for the best hyperparameters at each random seed. 

| Rerunnable implementation | ChatGPT authored the revised `src/data_collection.ipynb`, `src/collection_pipeline.py`, and `src/test_collection_pipeline.py`. This includes adapting the earlier collection logic, explicit monthly input loading, validation, separate rebuilt outputs, and automated checks. The original development notebook is in the original notebook folder.

| Repository documentation | ChatGPT generated and revised the README and setup/reproduction guidance. It also generated the optional documentation appendix reference files in `report/`.

The revised implementation was checked by the AI tool against the saved raw JSONs and labeled CSV, using sequential execution in fresh Python processes and five offline tests. We verified that it ran afterwards and passed tests.





## Conversation source

|"How to automate collection process for April-December" prompt, Chatgpt 4o, October 2026. https://chatgpt.com/s/t_6adbb78f7c3c8191a6c838cba9049bb2

|"Make my original notebook reproducible" prompt , Chatgpt 4o, October 2026. https://chatgpt.com/s/t_6adbba0025ec8191a173c71136132e56

|"Provide data descriptors and documentation for my 38 columns in a neat format and provide my outline for a readme with an appendix " prompt, Chaptgpt 4o, October 2026 | https://chatgpt.com/s/t_6adbba510f0881919b8c6ff944f9e6ac

| Chat Transcript for understanding codebase and refining XGBoost – "https://chatgpt.com/share/6b1b2de8-3a90-83ea-89a3-ea8391d94013"

## Shared model comparison and interpretation (`src/models.ipynb`)

The following ChatGPT assistance is credited in the markdown cells of `src/models.ipynb`.

- **Shared sampling methodology:** ChatGPT assisted with standardizing model comparison across logistic regression, random forest, SVM, and XGBoost. The shared setup uses the same seeded training samples, chronological August–October validation folds, coordinate-based prediction branches, and macro F1 for hyperparameter selection. [ChatGPT conversation](https://chatgpt.com/s/t_6b1714053ee48191b64f5a8427394dfa).
- **Refitting the winning models for the test set:** ChatGPT assisted with implementing the final evaluation loop that refits each seed's validation-winning model using its selected hyperparameters and a sample of the development data, evaluates it on the November–December test set, compares it with the majority-class baseline, and reports the mean and standard deviation of test macro F1. [ChatGPT conversation](https://chatgpt.com/s/t_6b17335ad404819191a33226c40ab6a4).
- **Permutation importance across all predictors:** ChatGPT assisted with restructuring the individual complaint-descriptor shuffle into a loop over all 14 predictors. Each feature is shuffled five times within the appropriate coordinate-availability groups, and the mean and standard deviation of the drop in test macro F1 are calculated using the fixed fitted XGBoost models. [ChatGPT conversation](https://chatgpt.com/s/t_6b177ad413fc8191b4540c267f4697e8).
- **Global SHAP implementation:** ChatGPT provided code that retrieves XGBoost's SHAP contributions for test requests, retains the reference prediction for each coordinate branch, combines one-hot encoded contributions into the original predictors, and ranks features by their mean absolute SHAP values. [ChatGPT conversation](https://chatgpt.com/s/t_6b177b59a918819198321948ac1a2562).
