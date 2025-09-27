# Railway Feedback System Using Machine Learning

A comprehensive web-based railway feedback and complaint management system that leverages machine learning techniques for automatic sentiment analysis and categorization of railway-related feedback and complaints.

## 🚂 Overview

This Railway Feedback System is designed to help railway authorities efficiently manage passenger feedback, complaints, and social media sentiment analysis. The system uses machine learning algorithms to automatically categorize complaints and analyze sentiment from various sources including social media posts.

## ✨ Features

### Multi-Role Access System
- **Admin Panel**: Complete system oversight and management
- **User Module**: Passenger feedback and complaint submission
- **Analyst Dashboard**: Data analysis and reporting tools
- **Complaints Handler**: Category-specific complaint resolution
- **Advertiser Section**: Railway advertisement management

### Core Functionalities

#### 🎯 Machine Learning Capabilities
- **Automatic Text Classification**: Uses ensemble learning (Naive Bayes, Logistic Regression, SVM) for complaint categorization
- **Sentiment Analysis**: Real-time sentiment detection for posts and comments
- **Multi-category Classification**: Automatically sorts complaints into categories:
  - Maintenance
  - Security
  - Emergency/Medical
  - Food & Catering
  - Travel Experience
  - Ticketing Issues
  - General Feedback
  - Resolution Status

#### 📊 Analytics & Reporting
- Real-time complaint statistics by category
- Sentiment analysis dashboards
- Solved vs. pending complaint tracking
- Data visualization for decision making

#### 💬 Communication Features
- User-to-user messaging system
- Friend request and chat functionality
- Complaint tracking and resolution updates
- Admin notifications

#### 🎫 Advertisement Management
- Railway advertisement posting system
- Admin approval workflow
- Advertisement viewing platform

## 🏗️ Technical Architecture

### Backend Technologies
- **Framework**: Flask (Python web framework)
- **Database**: MySQL with MySQLdb connector
- **Machine Learning**: 
  - scikit-learn for model training
  - Pandas & NumPy for data processing
  - TF-IDF and Count Vectorization for text processing
  - Ensemble methods (Voting Classifier)

### Frontend Technologies
- **HTML5/CSS3**: Responsive web design
- **Bootstrap**: UI framework
- **JavaScript**: Interactive functionality
- **Tooplate**: Professional web template

### Machine Learning Pipeline
1. **Text Preprocessing**: 
   - Lowercasing, URL/username removal
   - Emoji processing and normalization
   - Punctuation and digit handling
   - Single character removal

2. **Feature Extraction**:
   - TF-IDF Vectorization
   - N-gram analysis (unigrams and bigrams)

3. **Model Ensemble**:
   - Random Forest Classifier
   - Support Vector Machine (SVM)
   - Logistic Regression
   - Multinomial Naive Bayes
   - Voting Classifier for final predictions

## 📁 Project Structure

```
railway-system/
├── app.py                      # Main Flask application
├── database.py                 # Database operations and queries
├── clas_new.py                 # Machine learning classification module
├── train.csv                   # Training dataset for ML models
├── Railway Tweet.ipynb         # Jupyter notebook for data analysis
├── updated db.sql              # Database schema and initial data
├── templates/                  # HTML templates
│   ├── index.html             # Homepage
│   ├── admin.html             # Admin login
│   ├── user.html              # User login
│   ├── analyst.html           # Analyst dashboard
│   ├── complaints.html        # Complaints interface
│   ├── analysis.html          # Analytics dashboard
│   └── [other templates]
├── static/                    # Static files
│   ├── assets/               # CSS, JS, images
│   ├── vendor/               # Third-party libraries
│   └── ABOUT THIS TEMPLATE.txt
└── __pycache__/              # Python cache files
```

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.7+
- MySQL Server
- pip (Python package manager)

### Required Python Packages
```bash
pip install flask
pip install mysql-python  # or PyMySQL
pip install pandas
pip install numpy
pip install scikit-learn
pip install matplotlib
pip install seaborn
pip install wordcloud
pip install nltk
```

### Database Setup
1. Install MySQL and create a database named `railway`
2. Import the database schema:
   ```bash
   mysql -u root -p railway < "updated db.sql"
   ```
3. Update database credentials in `database.py`:
   ```python
   _conn = MySQLdb.connect(host="localhost", user="root",
                           passwd="your_password", db="railway")
   ```

### Application Configuration
1. Clone or download the project
2. Navigate to the project directory
3. Ensure all dependencies are installed
4. Update database connection settings
5. Run the application:
   ```bash
   python app.py
   ```
6. Access the application at `http://127.0.0.1:5000`

## 👥 User Roles & Access

### Default Login Credentials
- **Admin**: username: `admin`, password: `admin`
- **Users**: Register through the user registration page
- **Analysts**: Configured through admin panel
- **Complaint Handlers**: Category-specific access

### User Journey
1. **Registration**: Users register with personal details
2. **Login**: Role-based authentication
3. **Dashboard Access**: Personalized interface based on user type
4. **Interaction**: Submit complaints, view analytics, manage advertisements
5. **Resolution**: Track complaint status and receive updates

## 🤖 Machine Learning Model Details

### Dataset
- **Source**: `train.csv` containing labeled railway feedback data
- **Size**: 1,371+ samples
- **Labels**: 8 categories (maintenance, security, medical, food, travel, ticket, feedback, resolution)
- **Encoding**: ISO-8859-1

### Model Performance
- **Ensemble Approach**: Combines multiple algorithms for better accuracy
- **Real-time Prediction**: Instant categorization of new complaints
- **Continuous Learning**: Model can be retrained with new data

### Text Processing Features
- Emoji sentiment detection
- URL and mention cleaning
- Contraction expansion
- Special character normalization

## 📊 Analytics Dashboard

The system provides comprehensive analytics including:
- Complaint distribution by category
- Sentiment analysis trends
- Resolution rate tracking
- User engagement metrics
- Geographic distribution (if implemented)

## 🔒 Security Features

- Session management with Flask sessions
- Password protection for all user accounts
- Role-based access control
- SQL injection prevention through parameterized queries
- XSS protection through proper template rendering

## 🚀 Future Enhancements

- **Mobile Application**: React Native or Flutter app
- **Real-time Notifications**: WebSocket integration
- **Advanced Analytics**: More sophisticated ML models
- **Multi-language Support**: NLP for regional languages
- **Integration**: API connectivity with railway booking systems
- **Chatbot**: AI-powered customer service bot
- **Geolocation**: Location-based complaint tracking

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is developed for educational and research purposes. The template used is from Tooplate with appropriate attribution.

## 📞 Support

For support and queries:
- Create an issue in the repository
- Check the documentation in the `Railway Tweet.ipynb` notebook
- Review the database schema in `updated db.sql`

## 🏆 Acknowledgments

- **Template**: Tooplate 2116 Blugoon
- **ML Libraries**: scikit-learn, pandas, numpy
- **Web Framework**: Flask
- **Database**: MySQL
- **Frontend**: Bootstrap, FontAwesome

---

**Note**: This system is designed as a proof-of-concept for railway feedback management using machine learning. For production deployment, additional security measures, scalability improvements, and performance optimizations should be implemented.