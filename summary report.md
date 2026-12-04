{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "531cdd38-add4-40a3-b292-f2bc1dfa3d91",
   "metadata": {},
   "source": [
    "# Mall Customer Segmentation – Summary Report\n",
    "\n",
    "## 1. Business Problem and Dataset\n",
    "\n",
    "The main objective of this project was to divide mall customers into different groups based on their age, annual income, and spending behaviour. This helps mall management understand customer needs and create better marketing strategies.\n",
    "\n",
    "I used the Mall Customer Segmentation dataset, which contains 200 customer records. It includes CustomerID, Gender, Age, Annual Income, and Spending Score.\n",
    "\n",
    "## 2. Features Used for Clustering\n",
    "\n",
    "I used two feature sets:\n",
    "\n",
    "- **2D Features:** AnnualIncome and SpendingScore. These features help identify customer spending patterns and make cluster visualization easy.\n",
    "- **Additional Features:** Age, AnnualIncome, SpendingScore, and Gender (encoded). These features provide more information about customers and help create detailed customer profiles.\n",
    "\n",
    "The 2D feature set was useful for comparing algorithms, while the additional features helped understand customer groups in more detail.\n",
    "\n",
    "## 3. Algorithm Comparison\n",
    "\n",
    "I tested three unsupervised learning algorithms: K-Means, Hierarchical Clustering, and DBSCAN.\n",
    "\n",
    "The algorithms were evaluated using Silhouette Score, Davies-Bouldin Index, and Calinski-Harabasz Index.\n",
    "\n",
    "| Algorithm | Silhouette Score | Davies-Bouldin Index | Calinski-Harabasz Index | Noise % |\n",
    "|---|---:|---:|---:|---:|\n",
    "| K-Means | 0.555 | 0.572 | 248.649 | 0% |\n",
    "| Hierarchical | 0.479 | 0.643 | 143.589 | 0% |\n",
    "| DBSCAN | 0.597 | 0.473 | 263.612 | 25.5% |\n",
    "\n",
    "**DBSCAN performed best overall** because it achieved the highest Silhouette Score, lowest Davies-Bouldin Index, and highest Calinski-Harabasz Index. It identified some customers as noise points, which represented 25.5% of the dataset.\n",
    "\n",
    "K-Means also showed good stability, with a mean Silhouette Score of 0.555 and standard deviation of 0.000 across five runs.\n",
    "\n",
    "## 4. Customer Segments\n",
    "\n",
    "Using the K-Means additional-feature clustering results, I identified five customer personas:\n",
    "\n",
    "- **Cluster 0 – Careful Spenders:** Mostly middle-aged or older customers with moderate income and low spending.\n",
    "- **Cluster 1 – Young Male Big Spenders:** Relatively young male customers with high spending scores.\n",
    "- **Cluster 2 – Mature Budget Shoppers:** Older customers with moderate spending behaviour.\n",
    "- **Cluster 3 – High-Income Low Spenders:** Customers with high income but low spending scores.\n",
    "- **Cluster 4 – Young Female Big Spenders:** Relatively young female customers with high spending scores.\n",
    "\n",
    "I also tested the customer classification function on five hypothetical shoppers to predict their cluster labels and retail personas.\n",
    "\n",
    "## 5. Noise Point Analysis\n",
    "\n",
    "DBSCAN classified 25.5% of customers as noise points. These customers did not fit well into the main clusters and may have unique shopping patterns that need further investigation.\n",
    "\n",
    "## 6. Future Improvements\n",
    "\n",
    "In the future, I would like to:\n",
    "\n",
    "1. Collect more customer behaviour data, such as purchase history, visit frequency, and product preferences.\n",
    "2. Explore semi-supervised learning using labelled customer data.\n",
    "3. Build a real-time persona tagging API for a mall application.\n",
    "4. Provide personalized offers and recommendations based on customer groups.\n",
    "\n",
    "## 7. Conclusion\n",
    "\n",
    "This project helped me understand how unsupervised machine learning can be used for customer segmentation. I applied K-Means, Hierarchical Clustering, and DBSCAN and compared their performance using evaluation metrics. DBSCAN achieved the best overall internal metric results, while K-Means provided stable and easy-to-understand customer groups. These insights can help mall management improve marketing strategies and customer engagement."
   ]
  },
  {
   "cell_type": "markdown",
   "id": "a636affb-cb41-4964-974d-65790138b678",
   "metadata": {},
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.13.9"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
