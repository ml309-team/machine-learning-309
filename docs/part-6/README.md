# الجزء السادس — تقييم الموديل والواجهة + MiniBatch K-Means

**صاحب الجزء:** محمد حسين
**الموضوع:** تقييم الموديل والواجهة (Model Evaluation & GUI) + MiniBatch K-Means
**الفرع (branch):** `part-6-model-evaluation-gui`

## إيه اللي لازم يبقى في الجزء ده

- جدول مقارنة كل الخوارزميات على كل المقاييس: Silhouette و Davies-Bouldin و Calinski-Harabasz للكلاسترينج، و Accuracy و Precision و Recall و F1 و ROC-AUC للتصنيف.
- Confusion matrix، وفين بالظبط الموديل بيغلط.
- الموديل النهائي اللي اتختار، وليه هو بالتحديد.
- الواجهة (GUI): إيه اللي بتعمله، وإزاي بتشغل الموديل، وإزاي تتشغل على جهازك.
- MiniBatch K-Means: الفرق بينه وبين K-Means العادي في السرعة والنتيجة.

## الصور

حط صورك في فولدر `figures/` جوه نفس الفولدر ده، وبعدين اكتبها هنا كده:

![مقارنة الموديلات](figures/comparison.png)
![Confusion matrix](figures/confusion_matrix.png)
![الواجهة](figures/gui.png)

## النتايج والأرقام

| الموديل | Silhouette / F1 | Davies-Bouldin / ROC-AUC |
|---|---|---|
| ضع اسم الموديل | ضع الرقم | ضع الرقم |

## طريقة التسليم

اتبع الخطوات في [CONTRIBUTING.md](../../CONTRIBUTING.md).
