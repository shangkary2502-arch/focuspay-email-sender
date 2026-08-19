import streamlit as st
import pandas as pd
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from datetime import datetime

st.title("Bulk Email Sender with History")

# Store history in memory
if "history" not in st.session_state:
    st.session_state.history = []

# Create tabs on the website
tab1, tab2 = st.tabs(["📤 Upload & Send", "📜 Sending History"])

with tab1:
    uploaded_file = st.file_uploader("Upload your Excel File", type=["xlsx", "xls"])

    if uploaded_file is not None:
        df = pd.read_excel(uploaded_file)
        st.success("Excel File Loaded!")

        st.write("### Data Preview")
        st.dataframe(df.head())

        # Smart-matching columns helper
        cols = df.columns.tolist()
        def get_best_match(target_words, columns):
            for col in columns:
                for word in target_words:
                    if word in col.lower():
                        return col
            return columns[0] if columns else None

        st.write("### Step 2: Map Your Columns")
        col1, col2 = st.columns(2)
        with col1:
            name_col = st.selectbox("Select 'Customer Name' Column", cols, index=cols.index(get_best_match(['name', 'customer'], cols)))
            balance_col = st.selectbox("Select 'Balance Amount' Column", cols, index=cols.index(get_best_match(['balance', 'amount'], cols)))
        with col2:
            email_col = st.selectbox("Select 'Email' Column", cols, index=cols.index(get_best_match(['email', 'mail'], cols)))
            account_col = st.selectbox("Select 'Account Number' Column", cols, index=cols.index(get_best_match(['account', 'acc'], cols)))

        # Email Login Credentials
        st.write("### Step 3: Enter Your Email Credentials")
        sender_email = st.text_input("Your Gmail Address")
        sender_password = st.text_input("Your Gmail App Password (16-letter code)", type="password")

        # Send Button
        if st.button("Send Emails Now"):
            if not sender_email or not sender_password:
                st.error("Please enter both your email address and App Password.")
            else:
                progress_bar = st.progress(0)
                total_rows = len(df)

                for index, row in df.iterrows():
                    recipient = str(row[email_col]).strip()
                    msg_body = f"""Dear {row[name_col]},

This is an automated notification regarding your account details:
- Account Number: {row[account_col]}
- Outstanding Balance: RM {row[balance_col]}

Best regards,
Customer Support Team"""

                    try:
                        server = smtplib.SMTP('smtp.gmail.com', 587)
                        server.starttls()
                        server.login(sender_email, sender_password)

                        msg = MIMEMultipart()
                        msg['From'] = sender_email
                        msg['To'] = recipient
                        msg['Subject'] = "Account Balance Statement"
                        msg.attach(MIMEText(msg_body, 'plain'))

                        server.send_message(msg)
                        server.quit()

                        status = "Success"
                    except Exception as e:
                        status = f"Failed: {str(e)}"

                    st.session_state.history.append({
                        "Timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                        "Recipient": recipient,
                        "Name": row[name_col],
                        "Account": row[account_col],
                        "Status": status
                    })

                    progress_bar.progress((index + 1) / total_rows)

                st.success("All emails processed!")

with tab2:
    st.write("### Sent Email History Log")
    if len(st.session_state.history) > 0:
        history_df = pd.DataFrame(st.session_state.history)
        st.dataframe(history_df)
    else:
        st.info("No email history recorded yet.")