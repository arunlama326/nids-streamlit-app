# AI-Powered Network Intrusion Detection System

This project is an AI-Powered Network Intrusion Detection System (NIDS) built with Python and Streamlit. It uses a Random Forest machine learning model to analyze and classify network traffic in real-time.

The application provides an interactive web dashboard with the following features:

*   **Real-time Traffic Analysis:** Classifies network traffic as either "Benign" or "Malicious."
*   **Model Training:** Train the Random Forest model with adjustable parameters.
*   **Performance Metrics:** View model accuracy and a confusion matrix to evaluate its performance.
*   **Live Attack Simulator:** Test the model's detection capabilities by inputting custom network packet details.

## Technologies Used

*   Python
*   Streamlit
*   Pandas
*   Numpy
*   Scikit-learn
*   Seaborn
*   Matplotlib

## Installation and Usage

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repository-name.git
    cd your-repository-name
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the application:**
    ```bash
    streamlit run app.py
    ```

## Project Structure
```
.
├── app.py
├── requirements.txt
└── .gitignore
```
