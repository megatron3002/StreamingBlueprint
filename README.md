<h1>The Streaming Blueprint: Decoding a Film's Success [cite: 1]</h1>

<p><strong>Madhura Pote | Omkar Juvatkar [cite: 2]</strong><br>
<strong>Group 5 Data Visualization (DASC 5305) [cite: 3]</strong></p>

<hr>

<h2>Abstract [cite: 4]</h2>
<p>Despite decades of academic and industry interest, predicting a film's commercial success remains a difficult problem. [cite: 5] This paper examines the drivers of box office revenue through regression modeling and longitudinal genre trend analysis. [cite: 6] Using a filtered subset of a large publicly available film dataset, we compare three regression approaches Linear Regression, Random Forest, and XGBoost and find that ensemble methods substantially outperform the linear baseline. [cite: 7] We also trace how genre-level revenue patterns have shifted across decades. [cite: 8] Production budget emerges as the dominant predictor of revenue, with genre and release timing providing secondary but meaningful signal. [cite: 9]</p>

<h2>Introduction [cite: 10]</h2>
<p>The motion picture industry is one where creative and commercial imperatives are deeply intertwined. [cite: 11] A studio greenlighting a project must weigh variables ranging from production budget and genre to release timing, all before a single audience member buys a ticket. [cite: 12] As large-scale film databases have grown in availability, data-driven approaches to understanding box office performance have become increasingly tractable. [cite: 13] This project asks: What production-level and pre-release characteristics most reliably predict a film's box office revenue, and how have genre-level commercial trends evolved over time? [cite: 14] We address this through two analyses: a supervised regression task comparing models trained to forecast revenue from pre-release features, and a descriptive trend analysis examining how genre earning potential has shifted across decades. [cite: 15] Together, these offer a grounded perspective on what separates commercially successful films from those that underperform. [cite: 16]</p>

<h2>Literature Review [cite: 17]</h2>
<p>Early econometric work established that production budget, distributor scale, sequel status, and award recognition are among the most consistent predictors of theatrical performance (Pangarker & Smit, 2013). [cite: 18] More recent machine learning studies have built on this foundation. Gore et al. [cite: 19] (2022) found Random Forest outperformed linear regression and SVMs on IMDB and TMDB data at roughly 81% accuracy, while Chen et al. [cite: 20] (2023) confirmed that Random Forest yielded the lowest mean absolute error across five models tested for revenue prediction. [cite: 21] Zhang et al. (2024) further improved results by combining Random Forest with XGBoost in a fusion strategy, motivating our own focus on ensemble methods. [cite: 22]</p>

<p>Beyond prediction, genre has been shown to function as a time-varying cultural signal rather than a static label. [cite: 23] Chattopadhyay et al. (2023) documented systematic genre shifts across 26 years of film releases, which motivated our decade-level trend analysis alongside the regression task. [cite: 24] Release timing, while historically significant around holiday windows, has weakened as a standalone predictor as global distribution has grown more complex (Pangarker & Smit, 2013). [cite: 25]</p>

<h2>Data [cite: 26]</h2>
<p>Our analysis draws on the Full TMDB Movies Dataset 2024 (version 11), sourced from Kaggle and compiled from The Movie Database (TMDB) API. [cite: 27] The raw dataset contains approximately 1.37 million records across 24 features, including budget, revenue, genres, release date, runtime, language, popularity, and audience vote metrics. [cite: 28]</p>

<p>Since most records lack financial disclosures, we filtered to films with non-zero budget and revenue, a valid release date, and a "Released" status. [cite: 29] Popularity was capped at the 99th percentile to reduce outlier influence. After filtering, the working dataset contains approximately 13,000 films. [cite: 30]</p>

<p>Key preprocessing steps include: decomposing release date into year, month, and quarter; [cite: 31] log-transforming budget, revenue, and popularity to address right skew; winsorizing extreme values at the 1st and 99th percentiles; [cite: 32] one-hot encoding genres via a MultiLabelBinarizer; and grouping original language into the ten most common plus an "other" category. [cite: 33] Vote count is included as a post-release signal and is interpreted as such it represents the upper bound of accuracy when audience engagement data is available rather than a true pre-release feature. [cite: 34]</p>

<h2>Methodology [cite: 35]</h2>
<ul>
    <li><strong>Regression Modeling:</strong> We trained three models to predict log-transformed box office revenue: Ordinary Linear Regression as a baseline, Random Forest (200 trees, max depth of 15, minimum 5 samples per leaf), and XGBoost (300 estimators, learning rate of 0.05, max depth of 6, with subsampling at 80% of rows and columns). [cite: 36] The dataset was split 80/20 into training and test sets with a fixed random seed. [cite: 37] Model performance is evaluated using R², RMSE, and MAE on the held-out test set. [cite: 38] All numeric features were log-transformed or winsorized prior to model fitting, and no imputation was required as rows with missing values in the feature matrix were dropped. [cite: 39]</li>
    <li><strong>Genre Trend Analysis:</strong> Films were grouped by decade of release, and mean revenue was computed per genre per decade. [cite: 40] To avoid estimates driven by a handful of films, genre-decade combinations with fewer than 10 films were excluded. [cite: 41] We also examined revenue variation across release months using both mean and median revenue to assess seasonal patterns in commercial performance. [cite: 42]</li>
</ul>

<h2>Findings [cite: 43]</h2>
<h3>Revenue Prediction [cite: 44]</h3>

<table border="1">
    <thead>
        <tr>
            <th>Model</th>
            <th>R²</th>
            <th>RMSE</th>
            <th>MAE</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Linear Regression</td>
            <td>0.8697</td>
            <td>1.9479</td>
            <td>1.3153</td>
        </tr>
        <tr>
            <td>Random Forest</td>
            <td>0.8814</td>
            <td>1.8586</td>
            <td>1.1952</td>
        </tr>
        <tr>
            <td>XGBoost</td>
            <td>0.8849</td>
            <td>1.307</td>
            <td>1.1891</td>
        </tr>
    </tbody>
</table>
<p><em>Table 1. Regression model performance on the held-out test set (log-transformed revenue). [cite: 45, 46]</em></p>

<p>XGBoost achieved the highest R² and the lowest error of the three models, consistent with findings reported by Chen et al. [cite: 47] (2023) and Zhang et al. (2024). Random Forest outperformed Linear Regression by a meaningful margin, confirming that the relationships between budget, genre, and revenue are not well captured by a linear model. [cite: 48] The gap between Random Forest and XGBoost was smaller, suggesting that the primary gain from ensemble methods comes from moving away from linearity rather than from any one specific algorithm. [cite: 49]</p>

<p>Feature importance analysis from the XGBoost model identified log-budget as the single strongest predictor of revenue, followed by vote count, log-popularity, and release year. [cite: 64] Among genre indicators, genre crime contributed the most lift. This reinforces the long-standing finding that production investment is the most reliable ex-ante signal of commercial scale (Pangarker & Smit, 2013), while also showing that genre encoding adds incremental predictive value beyond financial inputs alone. [cite: 65]</p>

<h3>Genre and Seasonal Trends [cite: 67]</h3>
<p>By volume, Drama and Comedy are the most frequently produced genres in our dataset. [cite: 68] However, both rank below Action and Adventure in average revenue per film. [cite: 69] Animation is notable for consistently generating the highest average revenue across multiple decades a pattern likely tied to the family audience demographic, which drives strong opening weekends and robust home release sales. [cite: 70]</p>

<p>The decade-level analysis shows how genre success has changed over time. [cite: 94] Drama and Romance led revenue from the 1910s to 1930s, followed by Family films for the next three decades. [cite: 95] From the 1970s to 2010s, Adventure films earned the most, while War films lead in the current decade. [cite: 96] This likely reflects the rise of global markets and franchise films. [cite: 97]</p>

<h2>Conclusion [cite: 98]</h2>
<p>Movies released between May and July, and again in November and December, earned more on average, matching the summer and holiday release windows. [cite: 99] However, once budget and genre were considered, release month had only a small effect, suggesting studios often reserve these dates for films expected to perform well [cite: 100]</p>

<p>This paper examined the main drivers of box office success using a filtered subset of the TMDB Movies Dataset 2024. XGBoost outperformed Linear Regression and Random Forest, with production budget emerging as the strongest predictor of revenue. [cite: 101] Genre also improved predictions, while release timing had a smaller effect. [cite: 102]</p>

<p>The analysis found that Action and Animation films have produced the highest average revenues since the 1990s. [cite: 103] Seasonal release patterns explained some variation, but timing alone was not a major factor. [cite: 104]</p>

<p>For studios, the key takeaway is that budget and genre are the most controllable factors during pre-production. [cite: 105] Future research could include marketing spend, social media sentiment, and separate domestic versus international revenue to improve predictions. [cite: 106] A key limitation is selection bias, as the dataset favors major studio releases while many independent and international films lack complete financial data. [cite: 107]</p>

<hr>

<h2>References [cite: 108]</h2>
<ul>
    <li>Chattopadhyay, S., et al. (2023). Mapping movie genre evolution (1994-2019) using the role of cultural and temporal shifts: A thematic analysis. [cite: 109] PMC / PubMed Central. [cite: 110]</li>
    <li>Chen, S., Ni, S., Zhang, Z., & Zhang, Z. (2023). [cite: 110] The study for the influencing factors of the box office and prediction based on machine learning models. [cite: 111] In Proceedings of the 2nd International Conference on Artificial Intelligence, Robotics, and Communication (ICAIRC 2022). [cite: 112] Lecture Notes in Electrical Engineering, vol. 1063. Springer, Singapore. [cite: 113]</li>
    <li>Figueiredo, F., et al. (2023). Revisiting predictions of movie economic success: Random forest applied to profits. [cite: 114] PMC / PubMed Central. [cite: 115]</li>
    <li>Gore, M., Sheth, A., Abbad, S., Jain, P., & Mishra, P. (2022). [cite: 116] IMDB box office prediction using machine learning algorithms. International Journal for Research in Applied Science & Engineering Technology (IJRASET). [cite: 117]</li>
    <li>Mahmud, Q. I., et al. (2020). A machine learning approach to predict movie revenue based on pre-released movie metadata. [cite: 118] Journal of Computer Science, 16(6), 749-767. [cite: 119]</li>
    <li>McKenzie, J. (2023). The economics of movies (revisited): A survey of recent [cite: 120] literature. Journal of Economic Surveys. [cite: 121]</li>
    <li>Pangarker, N. A., & Smit, E. V. (2013). The determinants of box office performance in the film industry revisited. [cite: 122] Southern African Business Review, 17(1). [cite: 123]</li>
    <li>Zhang, Y., et al. (2024). Predicting movie box office based on machine learning, deep learning, and statistical methods. [cite: 124] In Proceedings of CONF-MLA 2024 Workshop. ResearchGate. [cite: 125]</li>
</ul>
