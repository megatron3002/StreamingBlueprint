<h1>The Streaming Blueprint: Decoding a Film's Success</h1>

<hr>

<h2>Abstract</h2>
<p>Despite decades of academic and industry interest, predicting a film's commercial success remains a difficult problem. This paper examines the drivers of box office revenue through regression modeling and longitudinal genre trend analysis. Using a filtered subset of a large publicly available film dataset, we compare three regression approaches Linear Regression, Random Forest, and XGBoost and find that ensemble methods substantially outperform the linear baseline. We also trace how genre-level revenue patterns have shifted across decades. Production budget emerges as the dominant predictor of revenue, with genre and release timing providing secondary but meaningful signal.</p>

<h2>Introduction</h2>
<p>The motion picture industry is one where creative and commercial imperatives are deeply intertwined. A studio greenlighting a project must weigh variables ranging from production budget and genre to release timing, all before a single audience member buys a ticket. As large-scale film databases have grown in availability, data-driven approaches to understanding box office performance have become increasingly tractable. This project asks: What production-level and pre-release characteristics most reliably predict a film's box office revenue, and how have genre-level commercial trends evolved over time? We address this through two analyses: a supervised regression task comparing models trained to forecast revenue from pre-release features, and a descriptive trend analysis examining how genre earning potential has shifted across decades. Together, these offer a grounded perspective on what separates commercially successful films from those that underperform.</p>

<h2>Literature Review</h2>
<p>Early econometric work established that production budget, distributor scale, sequel status, and award recognition are among the most consistent predictors of theatrical performance (Pangarker & Smit, 2013). More recent machine learning studies have built on this foundation. Gore et al. (2022) found Random Forest outperformed linear regression and SVMs on IMDB and TMDB data at roughly 81% accuracy, while Chen et al. (2023) confirmed that Random Forest yielded the lowest mean absolute error across five models tested for revenue prediction. Zhang et al. (2024) further improved results by combining Random Forest with XGBoost in a fusion strategy, motivating our own focus on ensemble methods.</p>

<p>Beyond prediction, genre has been shown to function as a time-varying cultural signal rather than a static label. Chattopadhyay et al. (2023) documented systematic genre shifts across 26 years of film releases, which motivated our decade-level trend analysis alongside the regression task. Release timing, while historically significant around holiday windows, has weakened as a standalone predictor as global distribution has grown more complex (Pangarker & Smit, 2013).</p>

<h2>Data</h2>
<p>Our analysis draws on the Full TMDB Movies Dataset 2024 (version 11), sourced from Kaggle and compiled from The Movie Database (TMDB) API. The raw dataset contains approximately 1.37 million records across 24 features, including budget, revenue, genres, release date, runtime, language, popularity, and audience vote metrics.</p>

<p>Since most records lack financial disclosures, we filtered to films with non-zero budget and revenue, a valid release date, and a "Released" status. Popularity was capped at the 99th percentile to reduce outlier influence. After filtering, the working dataset contains approximately 13,000 films.</p>

<p>Key preprocessing steps include: decomposing release date into year, month, and quarter; log-transforming budget, revenue, and popularity to address right skew; winsorizing extreme values at the 1st and 99th percentiles; one-hot encoding genres via a MultiLabelBinarizer; and grouping original language into the ten most common plus an "other" category. Vote count is included as a post-release signal and is interpreted as such it represents the upper bound of accuracy when audience engagement data is available rather than a true pre-release feature.</p>

<h2>Methodology</h2>
<ul>
    <li><strong>Regression Modeling:</strong> We trained three models to predict log-transformed box office revenue: Ordinary Linear Regression as a baseline, Random Forest (200 trees, max depth of 15, minimum 5 samples per leaf), and XGBoost (300 estimators, learning rate of 0.05, max depth of 6, with subsampling at 80% of rows and columns). The dataset was split 80/20 into training and test sets with a fixed random seed. Model performance is evaluated using R², RMSE, and MAE on the held-out test set. All numeric features were log-transformed or winsorized prior to model fitting, and no imputation was required as rows with missing values in the feature matrix were dropped.</li>
    <li><strong>Genre Trend Analysis:</strong> Films were grouped by decade of release, and mean revenue was computed per genre per decade. To avoid estimates driven by a handful of films, genre-decade combinations with fewer than 10 films were excluded. We also examined revenue variation across release months using both mean and median revenue to assess seasonal patterns in commercial performance.</li>
</ul>

<h2>Findings</h2>
<h3>Revenue Prediction</h3>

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
<p><em>Table 1. Regression model performance on the held-out test set (log-transformed revenue).</em></p>

<p>XGBoost achieved the highest R² and the lowest error of the three models, consistent with findings reported by Chen et al. (2023) and Zhang et al. (2024). Random Forest outperformed Linear Regression by a meaningful margin, confirming that the relationships between budget, genre, and revenue are not well captured by a linear model. The gap between Random Forest and XGBoost was smaller, suggesting that the primary gain from ensemble methods comes from moving away from linearity rather than from any one specific algorithm.</p>

<p>Feature importance analysis from the XGBoost model identified log-budget as the single strongest predictor of revenue, followed by vote count, log-popularity, and release year. Among genre indicators, genre crime contributed the most lift. This reinforces the long-standing finding that production investment is the most reliable ex-ante signal of commercial scale (Pangarker & Smit, 2013), while also showing that genre encoding adds incremental predictive value beyond financial inputs alone.</p>

<h3>Genre and Seasonal Trends</h3>
<p>By volume, Drama and Comedy are the most frequently produced genres in our dataset. However, both rank below Action and Adventure in average revenue per film. Animation is notable for consistently generating the highest average revenue across multiple decades a pattern likely tied to the family audience demographic, which drives strong opening weekends and robust home release sales.</p>

<p>The decade-level analysis shows how genre success has changed over time. Drama and Romance led revenue from the 1910s to 1930s, followed by Family films for the next three decades. From the 1970s to 2010s, Adventure films earned the most, while War films lead in the current decade. This likely reflects the rise of global markets and franchise films.</p>

<h2>Conclusion</h2>
<p>Movies released between May and July, and again in November and December, earned more on average, matching the summer and holiday release windows. However, once budget and genre were considered, release month had only a small effect, suggesting studios often reserve these dates for films expected to perform well.</p>

<p>This paper examined the main drivers of box office success using a filtered subset of the TMDB Movies Dataset 2024. XGBoost outperformed Linear Regression and Random Forest, with production budget emerging as the strongest predictor of revenue. Genre also improved predictions, while release timing had a smaller effect.</p>

<p>The analysis found that Action and Animation films have produced the highest average revenues since the 1990s. Seasonal release patterns explained some variation, but timing alone was not a major factor.</p>

<p>For studios, the key takeaway is that budget and genre are the most controllable factors during pre-production. Future research could include marketing spend, social media sentiment, and separate domestic versus international revenue to improve predictions. A key limitation is selection bias, as the dataset favors major studio releases while many independent and international films lack complete financial data.</p>

<hr>

<h2>References</h2>
<ul>
    <li>Chattopadhyay, S., et al. (2023). Mapping movie genre evolution (1994-2019) using the role of cultural and temporal shifts: A thematic analysis. PMC / PubMed Central.</li>
    <li>Chen, S., Ni, S., Zhang, Z., & Zhang, Z. (2023). The study for the influencing factors of the box office and prediction based on machine learning models. In Proceedings of the 2nd International Conference on Artificial Intelligence, Robotics, and Communication (ICAIRC 2022). Lecture Notes in Electrical Engineering, vol. 1063. Springer, Singapore.</li>
    <li>Figueiredo, F., et al. (2023). Revisiting predictions of movie economic success: Random forest applied to profits. PMC / PubMed Central.</li>
    <li>Gore, M., Sheth, A., Abbad, S., Jain, P., & Mishra, P. (2022). IMDB box office prediction using machine learning algorithms. International Journal for Research in Applied Science & Engineering Technology (IJRASET).</li>
    <li>Mahmud, Q. I., et al. (2020). A machine learning approach to predict movie revenue based on pre-released movie metadata. Journal of Computer Science, 16(6), 749-767.</li>
    <li>McKenzie, J. (2023). The economics of movies (revisited): A survey of recent literature. Journal of Economic Surveys.</li>
    <li>Pangarker, N. A., & Smit, E. V. (2013). The determinants of box office performance in the film industry revisited. Southern African Business Review, 17(1).</li>
    <li>Zhang, Y., et al. (2024). Predicting movie box office based on machine learning, deep learning, and statistical methods. In Proceedings of CONF-MLA 2024 Workshop. ResearchGate.</li>
</ul>
