---

**Release Version:** `v3`

### Key Changes:
1. **Proc Tabulate (New Feature)**:
   - Implemented operations for Descriptive Statistics and Quantile Statistics.
   - Added Cross Tab functionality.
   - Introduced Transposed Table functionality.
   - Enabled Label Change for Variables and Statistical Functions.
   - Added support for Total Rows functionality.
   - Implemented two-level data cuts.
   - Introduced Format Change/Statement functionality.
   - Enabled Multidimensional Table creation.
   - Enhanced to support multiple analysis variables.
   - Improved by displaying only valuable information (PRINTMISS).
   - Introduced multilabel formatting.
   - Implemented ALL or SubALL functionality.
   - Partial support for multipage tables.
   - Added support for applying CSS styles to Proc tables.
   - Enabled Sorting Functionality.
   - Improved support for operations on the row side.
   - Added special symbol handling in Proc table data (e.g., dollar, percentage).
   - Introduced Hypothesis Testing (CHI Square and F-test).

2. **API Key-based Access to SDK**:
   - Users must set the API key in the system environment variables to access all services of ML_Studio via the SDK.

3. **Model Evaluation Job**:
   - New job for evaluating the Model Card and Prediction Card post-training.
   - Allows evaluation with additional data to assess model performance.

4. **Updated Split Job**:
   - Now supports setting test size and validation size to 0.
   - Split data is evenly distributed across training, validation, and test sets.

5. **Direct Model Use After Ingestion**:
   - Models can now be used directly with preprocessed data without needing other jobs.
   - Users can pass only training data, and validation/test data are optional.
   - Model evaluation can be run later for test data if needed (mandatory for generating Model Card or Prediction Card).

### Enhancements:
- Even data distribution in updated Split Job.

### Deployment Notes:
- Ensure that the API key is set as an environment variable before using the SDK.

---