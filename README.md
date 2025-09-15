# 🚖 Uber Ride Data Analysis

This project explores Uber ride data to understand trends in booking status, vehicle types, demand patterns, and customer preferences. The analysis is supported with visualizations and insights.

Dataset used: [Uber Dataset](uber_data.csv)
[Kaggle Dataset Link](https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard)

---

## 📊 Visualizations & Analysis

### **Figure 1: Distribution of Booking Status**
![Booking Status](c1af858e-3d54-48c6-973b-1e2787a33d1b.png)
- Most rides are **successfully completed**, showing overall reliability.
- A notable share is cancelled by **drivers**, followed by **No Driver Found** and customer cancellations.  
- **Incomplete rides** are minimal, indicating rare operational issues.

---

### **Figure 2: Most Popular Vehicle Types**
![Vehicle Types](7222e72f-f465-4269-8415-579108003082.png)
- **Auto rides dominate**, reflecting affordability and convenience.   
- **Go Mini and Go Sedan** follow as popular economical options.  
- Larger vehicles like **Uber XL** are least preferred due to higher fares.  

---

### **Figure 3: Rides by Day of the Week**
![Day of Week](e6c7992a-f171-4da4-bd28-179fae5a9a34.png)
- Ride volume is **stable across weekdays and weekends**.  
- Suggests Uber is used for both **work commutes** and **leisure travel**.  

---

### **Figure 4: Hourly Ride Distribution**
![Hourly Rides](3c0a02ff-deb4-49e7-a7d7-d2d6e9bfd09c.png)
- Clear **evening peak (6 PM – 9 PM)** for office commute and leisure.  
- **Morning peak (8 AM – 10 AM)** for office travel.  
- Very low rides during **late-night/early-morning hours**.  

---

### **Figure 5: Ride Distance vs Booking Value**
![Distance vs Value](f259b525-ea2e-41b5-870d-950821484ffb.png)
- Strong **positive correlation** between distance and booking value.  
- **Completed rides** dominate across distances.  
- **Cancellations** appear more frequently on **short rides**, likely due to low fare values.  

---

### **Figure 6: Payment Method Distribution**
![Payment Methods](58aeb66c-3f68-457a-a741-eddbcfa7f429.png)
- **UPI** is the most preferred payment method (~50%).  
- **Cash** and **Uber Wallet** follow.  
- **Debit/Credit cards** are least used, showing a shift toward **mobile-first payments**.  

---

### **Figure 7: Monthly Trends in Bookings**
![Monthly Trends](1c9c9c4f-383e-4a2e-a9d7-976c184d2fc1.png)
- Booking volume is **highly volatile and seasonal**, not stable year-round.  
- Clear **peak in July (~12,880 rides)** and a sharp **dip in February (~11,920 rides)**.  
- Suggests that while **weekly routines are stable (Fig. 3)**, overall demand is impacted by **seasonal factors or events**.  

---

### **Figure 8: Booking Status by Vehicle Type**
![Booking by Vehicle Type](07ba87bb-d7e5-42ed-8705-48d15b5504a7.png)
- **Auto** has the highest booking volume but also the most **"No Driver Found" incidents**, showing a **supply-demand gap**.  
- **Driver cancellations** are a problem across **high-volume services** (Auto, Go Mini, Bike, Go Sedan).  
- **Lower-volume services** like eBike and Uber XL show **higher fulfillment rates**.  

---

### **Figure 9: Vehicle Type Market Share**
![Vehicle Type Share](b871e320-e86d-428d-bc99-41595623e335.png)
- Confirms the **market hierarchy** from Figure 2.  
- **Auto and Go Mini** are the **market leaders**, holding the largest share.  
- **Go Sedan and Bike** form the next tier.  
- **Premier Sedan, eBike, and Uber XL** remain niche services.  

---

### **Figure 10: Correlation Heatmap**
![Correlation Heatmap](a01e9f28-4d2c-4a41-b486-edc46668c7cf.png)
- Shows **lack of linear correlation** between operational metrics.  
- Pairs like **Ride Distance vs Driver Ratings**, **Booking Value vs Customer Rating**, and wait times (**Avg VTAT/Avg CTAT**) show values near **0.00**.  
- Key Insight: **ride distance, price, and wait times do not directly influence ratings** in this dataset.  

---

## 📝 Conclusion

- Uber shows **reliability** in its high number of completed rides, but **driver cancellations** and **"No Driver Found" incidents** remain major hurdles.  
- **Autos and compact cars (Go Mini, Go Sedan)** dominate demand, but Autos face a **supply shortage** despite being the most requested.  
- Demand patterns are **stable across weekdays**, but **volatile across months** with a **peak in July** and **dip in February**.  
- **Daily demand peaks** occur in the **morning (8–10 AM)** and **evening (6–9 PM)** rush hours.  
- **Booking value grows with distance**, but other factors like ratings and wait times show **no clear correlation**.  
- Customers strongly prefer **UPI payments**, highlighting the need for **mobile-first digital wallet support**.  

---