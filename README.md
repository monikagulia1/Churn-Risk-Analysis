# 📊 Customer Segmentation & Churn Analysis  

This project focuses on cleaning, preparing, and analysing e-commerce customer data to understand customer demographics, purchase behaviour, and churn patterns.  

---

## 🔧 Data Cleaning & Preparation  
The dataset underwent several cleaning steps to ensure accuracy and reliability:  

- **Duplicates removed** to avoid bias.  
- **Missing values handled** (rows with incomplete or invalid data were dropped).  
- **Column adjustments:**  
  - Dropped redundant column: *Total Purchase Amount* (duplicate information).  
  - Added new derived columns:  
    - **`Total Purchase Amount`** = `Product Price` × `Quantity`  
    - **`Age Group`** (categorised into: *18–25, 26–35, 36–45, 46–55, 55+*)  
    - **`Returns`** redefined as:  
      - `0.0 → No Return`  
      - `1.0 → Return`  

✅ Final cleaned dataset ensured consistent formatting and removal of unnecessary fields.  

---

## 📈 RFM Segmentation Results  

Customers were segmented using **Recency, Frequency, and Monetary (RFM)** analysis.  

### Segment Distribution
| Segment               | Count  | % of Customers |
|------------------------|--------|----------------|
| Lost Customers         | 2,215  | 4.51%          |
| General Customers      | 19,274 | 39.22%         |
| Best Customers         | 2,056  | 4.18%          |
| New Customers          | 8,105  | 16.49%         |
| Promising Customers    | 5,118  | 10.41%         |
| Slipping Customers     | 6,096  | 12.40%         |
| Spending Customers     | 3,113  | 6.33%          |
| Loyal Customers        | 3,169  | 6.45%          |

### Average Behaviour by Segment
| Segment              | Recency | Frequency | Monetary |
|-----------------------|---------|-----------|----------|
| Lost Customers        | 26      | 2         | 854      |
| General Customers     | 15      | 5         | 3,767    |
| Best Customers        | 3       | 7         | 6,105    |
| New Customers         | 3       | 3         | 2,150    |
| Promising Customers   | 15      | 4         | 2,660    |
| Slipping Customers    | 22      | 3         | 1,774    |
| Spending Customers    | 18      | 4         | 5,192    |
| Loyal Customers       | 18      | 6         | 3,290    |

---

## 🧑‍🤝‍🧑 Demographics & Behavioural Analysis of Churn Customers  

Focus: **Slipping** and **Lost Customers** (high churn risk).  

### Gender Distribution
- Female: **4,082**  
- Male: **4,229**  

👉 Churn is **balanced across genders**, slightly higher among males.  

### Age Group Distribution
- 18–25: **1,292**  
- 26–35: **1,576**  
- 36–45: **1,550**  
- 46–55: **1,569**  
- 55+: **2,324**  

👉 **Older customers (55+) show the highest churn risk.**  

### Payment Method & Churn
- Cash: **2,791**  
- Credit Card: **2,811**  
- PayPal: **2,709**  

👉 Churn is **evenly spread across payment methods**, showing no strong bias.  

### Product Category & Churn
- Books: **2,061**  
- Clothing: **2,122**  
- Electronics: **2,109**  
- Home: **2,019**  

👉 Churn risk is **consistent across categories**, slightly higher in *Clothing*.  

### Returns & Churn
- No Return: **4,156**  
- Return: **4,155**  

👉 Churn is **split equally between returners and non-returners**.  

---

## 🚀 Key Insights  

1. **55+ age group** customers are most at risk of churn.  
2. **No strong bias** in churn by gender, payment method, or product category.  
3. **Returns do not strongly influence churn** – equal distribution observed.  
4. **Best and Spending Customers** show high frequency & monetary values → should be prioritised for retention.  

---

## 💡 Next Steps  

- Develop **personalised retention campaigns** for older customers.  
- Strengthen **loyalty programs** to move *Promising* → *Loyal*.  
- Apply **predictive modelling** to proactively identify churn risk earlier.  

---

✨ This analysis provides a strong foundation for **customer retention strategy design** and **business growth planning**.  
