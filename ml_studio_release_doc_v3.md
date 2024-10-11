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

6. **Random State in Model**:
   - Updated the model to accept `random_state` as an input variable. The default value is 42, but users can provide their own value.

7. **Process Manager**:
   - Created a Process Manager to track and manage running tasks. Users can view running tasks, terminate long-running tasks, and be notified about task state (running, success, failure) when re-running tasks after closing and reopening the application.

8. **UI for API Key Generation**:
   - Created a UI for generating API keys, restricted to SuperUser access. Full access will be available post-deployment.

9. **Gradient Boost Issue Fix**:
   - Fixed an issue with Gradient Boost not working properly on multilabel data. It now supports multilabel data.

10. **Docstring Updates**:
    - Updated docstrings regarding job names and optional input variable availability.

### Enhancements:
- Even data distribution in updated Split Job.

### Upcoming Tasks:
- **Correlation Matrix for Big Data**: To be implemented in data profiling. Needs further discussion due to time complexity, especially with a large number of columns (e.g., 5000 columns).
- **Custom Threshold for Classification Models**: Will allow passing a threshold for classification predictions (default is 0.5 in scikit-learn). This feature will be included in the next release.

### Deployment Notes:
- Ensure that the API key is set as an environment variable before using the SDK.

---