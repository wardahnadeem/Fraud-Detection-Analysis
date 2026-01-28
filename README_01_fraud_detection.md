# 📊 ACCA Transaction Fraud Detection & Error Analysis

## Overview
This notebook performs comprehensive rule-based fraud detection and error analysis on ACCA accounting transaction data. It implements multiple fraud detection rules based on accounting principles and statistical anomaly detection to identify suspicious transactions.

## 🎯 Objectives
- Detect fraudulent transactions using rule-based analysis
- Identify data quality errors and anomalies
- Generate comprehensive fraud risk scores
- Create detailed fraud analysis reports
- Provide actionable fraud prevention recommendations

## 📋 Prerequisites

### Required Libraries
```bash
pip install pandas numpy matplotlib seaborn
```

### Dataset Requirements
- **File**: `acca_transactions.csv`
- **Expected Columns**: 
  - Transaction_ID
  - Date
  - Account
  - Amount
  - Type (Credit/Debit)
  - Category
  - Fraud (0/1)

## 🚀 Getting Started

### For Google Colab
1. Upload your dataset to Google Drive
2. Mount your drive in Colab:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Update the file path in the notebook:
   ```python
   df = pd.read_csv('/content/drive/MyDrive/acca_transactions.csv')
   ```

### For Local Execution
1. Place `acca_transactions.csv` in the same directory as the notebook
2. The notebook will automatically load it from the current directory

## 📊 Notebook Contents

### 1. Setup & Data Loading
- Import required libraries
- Load and validate dataset
- Initial data inspection

### 2. Initial Data Exploration
- Dataset overview and statistics
- Existing fraud label analysis
- Categorical and numerical feature distribution

### 3. Fraud Detection Rules
The notebook implements 6 fraud detection rules:

#### Rule 1: Statistical Outlier Detection
- Identifies transactions with Z-scores > 3
- Flags unusually high or low amounts

#### Rule 2: Accounting Logic Violations
- Detects suspicious account-type-category combinations
- Examples:
  - Accounts Receivable crediting purchases
  - Accounts Payable debiting sales
  - Cash account anomalies

#### Rule 3: Round Number Detection
- Flags suspiciously round amounts (e.g., $1000, $2000)
- Higher risk for amounts > $1000

#### Rule 4: High-Frequency Transaction Detection
- Identifies accounts with > 5 transactions per day
- Detects potential automated fraud attempts

#### Rule 5: Weekend Transaction Detection
- Flags transactions occurring on weekends
- Unusual for business accounting

#### Rule 6: Duplicate Amount Detection
- Identifies identical amounts on the same day
- Potential duplicate entry fraud

### 4. Error Detection
- Missing values
- Negative amounts
- Zero amounts
- Invalid dates
- Duplicate transaction IDs

### 5. Comprehensive Analysis
- Risk score calculation (0-150 scale)
- Risk categorization (Very Low, Low, Medium, High, Critical)
- Fraud analysis by account type
- Fraud analysis by transaction category
- Temporal fraud patterns
- Top high-risk transactions

### 6. Final Fraud Report
Generates a comprehensive report including:
- Executive summary
- Fraud detection breakdown
- Highest risk accounts and categories
- Temporal patterns
- Data quality issues

### 7. Recommendations
Provides actionable recommendations:
- Immediate actions for high-risk transactions
- Process improvements
- Monitoring enhancements
- Training and awareness programs
- Technology upgrades

## 📈 Output Files

The notebook generates three CSV files:

1. **fraud_detection_results.csv**
   - All transactions with fraud detection results
   - Includes risk scores and fraud reasons
   
2. **high_risk_transactions.csv**
   - Transactions with risk score ≥ 40
   - Sorted by risk score (highest first)

3. **fraud_detection_report.txt** (console output)
   - Comprehensive fraud analysis report

## 🎨 Visualizations

The notebook includes multiple visualizations:
- Fraud distribution charts (bar and pie)
- Risk score distribution histograms
- Fraud analysis by account type
- Fraud analysis by category
- Monthly fraud trends
- Confusion matrices

## ⚙️ Customization Options

### Adjust Risk Score Weights
Modify the risk score additions in each rule:
```python
fraud_df.loc[mask, 'Risk_Score'] += 25  # Change this value
```

### Modify Detection Thresholds
```python
# Z-score threshold for outliers
outlier_mask = np.abs(fraud_df['Amount_ZScore']) > 3  # Adjust threshold

# High-frequency threshold
high_freq = daily_counts[daily_counts['Daily_Count'] > 5]  # Adjust count
```

### Add Custom Fraud Rules
Add new detection rules in Section 3:
```python
# Custom Rule Example
custom_mask = (fraud_df['Amount'] > 4500) & (fraud_df['Category'] == 'Misc')
fraud_df.loc[custom_mask, 'Detected_Fraud'] = 1
fraud_df.loc[custom_mask, 'Fraud_Reasons'] += 'Custom Rule Violation; '
fraud_df.loc[custom_mask, 'Risk_Score'] += 20
```

## 📊 Risk Score Interpretation

| Risk Score | Category | Action Required |
|------------|----------|-----------------|
| 0-20 | Very Low | Routine monitoring |
| 21-40 | Low | Weekly review |
| 41-60 | Medium | Daily review |
| 61-80 | High | Immediate investigation |
| 81+ | Critical | Urgent action required |

## 🔍 Key Metrics

The analysis tracks:
- **Total Frauds Detected**: Number of flagged transactions
- **Fraud Rate**: Percentage of fraudulent transactions
- **Risk Score Distribution**: Spread of risk across transactions
- **Detection Accuracy**: Overlap with existing fraud labels
- **False Positive Rate**: Additional flagged transactions

## 💡 Best Practices

1. **Regular Updates**: Run analysis weekly or monthly
2. **Threshold Tuning**: Adjust detection thresholds based on results
3. **Manual Review**: Always investigate high-risk transactions
4. **Documentation**: Maintain records of fraud investigations
5. **Feedback Loop**: Update rules based on confirmed fraud cases

## 🐛 Troubleshooting

### Common Issues

**Issue**: "File not found error"
- **Solution**: Check file path and ensure dataset is in correct location

**Issue**: "Missing column error"
- **Solution**: Verify dataset has all required columns

**Issue**: "Memory error with large datasets"
- **Solution**: Process data in chunks or increase available RAM

**Issue**: "No frauds detected"
- **Solution**: Check if fraud column exists, adjust detection thresholds

## 📚 Additional Resources

- [Fraud Detection Best Practices](https://www.acfe.com/)
- [Accounting Standards](https://www.ifrs.org/)
- [Data Quality Guidelines](https://www.iso.org/)

## 🤝 Contributing

To improve this notebook:
1. Test with your specific dataset
2. Add custom fraud detection rules
3. Optimize visualization styles
4. Share feedback on detection accuracy

## 📝 Notes

- This notebook uses **rule-based detection** - it's deterministic and interpretable
- For machine learning-based detection, see the companion notebook: `02_ml_model_training.ipynb`
- Results should be reviewed by fraud investigation teams
- Risk scores are cumulative based on multiple rule violations

## ⚖️ Disclaimer

This notebook is for educational and analytical purposes. Fraud detection results should be:
- Reviewed by qualified professionals
- Validated against business context
- Used as part of a comprehensive fraud prevention strategy
- Not used as the sole basis for fraud accusations

## 📧 Support

For questions or issues:
- Review the troubleshooting section
- Check dataset format requirements
- Verify all dependencies are installed
- Test with sample data first

---

**Version**: 1.0  
**Last Updated**: January 2026  
**Author**: Fraud Detection System  
**License**: MIT
