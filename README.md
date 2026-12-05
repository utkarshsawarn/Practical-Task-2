Missing Data and Outliers


I have produced work analysing methods of data preprocessing. All my analysis was done in Google Colab using Python. I used a notebook to analyse the data for Missing Data and outliers. I analysed the impact of different data preprocessing methods on both the data and a regression model.


Data


There are 100 students in the data. As I did not have access to a file, I input my data directly into my notebook so no upload is required. The data has the following columns:


student_id

gender

study_hours

attendance

previous_score

math_score

reading_score

final_grade


I produced an original version of the data. I then introduced Missing Data and outliers to this. This enables me to analyse how well different data preprocessing techniques approximate to the original data. There are approximately 10 missing values per data column and 6 in final_grade. Therefore 43 students have at least one missing value. I also entered 11 artificial outliers in the data. Examples of this include high study hours (16.5), poor attendance (12%) and a low final grade (3). To analyse your own data, edit my data input cell to: pd.read_csv("your_file.csv").

Analysis


I analysed the extent of Missing Data and produced a heatmap to visualise the locations of missing values.

I performed mean imputation, median imputation and linear interpolation to fill in Missing Data. I also analysed the effect of deleting rows. To analyse the preprocessed data, I compared the filled values to the original data using RMSE.

Using z-score and modified z-score (with cut-offs of 3 and 3.5 respectively) I analysed and located outliers.

I analysed the effect of converting outliers to Missing Data and then filling in the data, and also analysed the effect of capping outliers.

I produced 9 data preprocessing pipelines and analysed the mean, standard deviation, skew and correlation of final grades.

I produced a linear regression model for each of the preprocessed data sets. I analysed the model’s performance on clean rows. Performance was analysed using R2 and RMSE.


Analysis results

Approximately 10% of data was missing. Deleting students with Missing Data reduced my data to 57 students. Therefore, it is preferable to impute data in a small data set. Both mean and median imputation produced the best results (RMSE 8.58 and 8.49 respectively). Interpolation was less effective (RMSE 10.91) as there is no temporal ordering of students.

Whilst both the modified z-score and z-score detected some of my artificial outliers, the modified z-score detected 10/11 and the z-score only 8. The presence of outliers caused the standard deviation to increase and this obscured the moderate outliers from the z-score. One mild outlier (attendance of 46.5) could not be detected by either method.


Analysing outliers successfully made the standard deviation and correlation of final grades similar to that of the original data. The standard deviation reduced to 5.9 (from 6.4 for clean data) and the correlation between study hours and final grade increased to 0.34 (from 0.33 for clean data).


Capping was less effective than converting outliers to Missing Data and imputing as the outlier remains at the cap.

Outliers should not automatically be deleted. Typing errors can be amended and, however, authentic extreme values should be retained.

With 100 students in my data set, my results are not highly consistent and should therefore be treated as tentative.

Results

My test data comprised 30 students. Fidelity RMSE measures how well preprocessed data approximates to original data.

Pipeline Rows Std of grade Corr (study hours, grade) Fidelity RMSE Test R2

Drop missing rows 57 11.135 0.159 4.638 0.619

Mean imputation 100 9.519 0.121 6.090 0.684

Median imputation 100 9.519 0.120 6.077 0.687

Interpolation 100 9.542 0.131 6.429 0.691

z-score to NaN + mean 100 6.421 0.236 3.098 0.789

Modified z to NaN + mean 100 5.911 0.337 2.980 0.774

Modified z cap + mean 100 7.168 0.197 4.182 0.732

Modified z to NaN + median 100 5.912 0.330 2.972 0.772

Modified z to NaN + interpolation 100 5.982 0.358 3.635 0.770

Standard deviation of final grade for clean data was 6.371 and correlation was 0.333.

All outlier analysing pipelines outperformed those only analysing Missing Data. The modified z-score pipelines most closely resembled clean data. As my test data is limited in size, the R2 can be greatly affected by one student. Thus fidelity RMSE is a more reliable performance measure.

Output

Below are screenshots from my Google Colab notebook.

Heatmap showing Missing Data

Study hours distribution after imputation

Outlier graphs

Graphs of fidelity RMSE and test R2

Box plot of final grade pre and post data preprocessing

Links

https://colab.research.google.com/drive/1n1knn2E1nMSOhVvR-kip1Ht3ME5i_shY

How to run

Launch Google Colab.

Select File → Upload notebook. Choose Data_Preprocessing_Missing_Outliers.ipynb.

Select Runtime → Run all.

Files

DataPreprocessingMissingOutliersGoogleColab.ipynb – notebook containing code and output

studentdatamissingoutliers.csv – data file

Output screenshots from notebook

Libraries


pandas, numpy, matplotlib, seaborn, scikit-learn


Author


Utkarsh Sawarn
