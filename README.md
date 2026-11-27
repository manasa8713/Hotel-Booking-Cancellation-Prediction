# Hotel-Booking-Cancellation-Prediction
Hotel Booking Cancellation Prediction using Machine Learning to identify potential booking cancellations and support data-driven decision-making in the hospitality industry.

# Hotel Booking Cancellation Prediction

## 1. Problem Statement

The objective of this project is to predict whether a hotel booking will be cancelled based on booking and customer-related information.

## 2. Approach

The project follows these steps:

- Data loading and exploration
- Missing value handling
- Feature engineering
- Feature selection
- Data preprocessing
- Model training
- Hyperparameter tuning
- Model evaluation
- Streamlit deployment

## 3. Machine Learning Models

The following models were evaluated:

- Logistic Regression
- Decision Tree
- K-Nearest Neighbors (KNN)
- Voting Classifier
- Random Forest

## 4. Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## 5. Streamlit Application

A Streamlit application was developed to allow users to enter hotel booking details and predict whether the booking is likely to be cancelled.

## 6. Project Structure

hotel_booking_project/

    data/
    notebooks/
    src/
        preprocessing.py
        train.py
        predict.py
    models/
        model.pkl
    app/
        app.py
    requirements.txt
    README.md

## 7. How to Run

Install the required libraries:

pip install -r requirements.txt

Run the Streamlit application:

streamlit run app/app.py

## 8. Conclusion

This project demonstrates the use of machine learning techniques for predicting hotel booking cancellations and deploying the trained model using Streamlit.
