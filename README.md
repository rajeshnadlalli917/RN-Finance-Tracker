# RN-Finance-Tracker
import streamlit as st
import pandas as pd
import sqlite3
import plotly.express as px
from datetime import datetime

# --- 1. డేటాబేస్ సెటప్ (DBMS) ---
def init_db():
    conn = sqlite3.connect('rn_finance.db', check_same_thread=False)
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS transactions
                 (id INTEGER PRIMARY KEY AUTOINCREMENT, 
                  date TEXT, description TEXT, category TEXT, 
                  amount REAL, type TEXT)''')
    conn.commit()
    return conn

conn = init_db()

# --- 2. యాప్ డిజైన్ సెట్టింగ్స్ ---
st.set_page_config(page_title="RN Finance Hub", layout="wide", page_icon="📈")
st.title("📊 RN Creations: ఫైనాన్స్ & ఛానెల్ ట్రాకర్")
st.markdown("మీ రోజువారీ ఆదాయం మరియు ఖర్చులను ఇక్కడ సులభంగా నమోదు చేయండి.")

# --- 3. డేటా ఎంట్రీ (Sidebar) ---
with st.sidebar:
    st.header("📝 కొత్త వివరాలు")
    with st.form("entry_form", clear_on_submit=True):
        date = st.date_input("తేదీ", datetime.now())
        desc = st.text_input("వివరణ (ఉదా: YouTube Mic, Salary)")
        cat = st.selectbox("కేటగిరీ", ["Content Creation", "Travel", "Food", "Tech", "Salary", "Others"])
        amt = st.number_input("మొత్తం (₹)", min_value=0.0)
        ttype = st.radio("రకం", ["Income", "Expense"])
        
        submitted = st.form_submit_button("సేవ్ చేయండి")
        if submitted:
            if desc and amt > 0:
                conn.execute('INSERT INTO transactions (date, description, category, amount, type) VALUES (?,?,?,?,?)',
                             (str(date), desc, cat, amt, ttype))
                conn.commit()
                st.success("వివరాలు సేవ్ అయ్యాయి!")
                st.rerun()

# --- 4. డేటా అనలిటిక్స్ డ్యాష్‌బోర్డ్ ---
df = pd.read_sql_query("SELECT * FROM transactions", conn)

if not df.empty:
    # ముఖ్యాంశాలు (Metrics)
    inc = df[df['type'] == 'Income']['amount'].sum()
    exp = df[df['type'] == 'Expense']['amount'].sum()
    bal = inc - exp

    col1, col2, col3 = st.columns(3)
    col1.metric("మొత్తం ఆదాయం", f"₹{inc:,.2f}")
    col2.metric("మొత్తం ఖర్చులు", f"₹{exp:,.2f}", delta=f"-{exp:,.2f}", delta_color="inverse")
    col3.metric("నికర నిల్వ (Balance)", f"₹{bal:,.2f}")

    st.divider()

    # గ్రాఫ్స్ (Charts)
    c1, c2 = st.columns(2)
    with c1:
        st.subheader("🥧 ఖర్చుల విభజన (Expenses)")
        exp_df = df[df['type'] == 'Expense']
        if not exp_df.empty:
            fig = px.pie(exp_df, values='amount', names='category', hole=0.4)
            st.plotly_chart(fig, use_container_width=True)
    
    with c2:
        st.subheader("📋 లావాదేవీల జాబితా")
        st.dataframe(df.sort_values(by='id', ascending=False), use_container_width=True, hide_index=True)

    # డేటా మేనేజ్‌మెంట్ (Delete)
    with st.expander("⚙️ అడ్వాన్స్‌డ్: రికార్డ్ తొలగించండి"):
        del_id = st.number_input("ID నంబర్ ఎంటర్ చేయండి", min_value=int(df['id'].min()))
        if st.button("Delete Record", type="primary"):
            conn.execute('DELETE FROM transactions WHERE id = ?', (del_id,))
            conn.commit()
            st.warning(f"ID {del_id} తొలగించబడింది.")
            st.rerun()
else:
    st.info("ఇంకా ఏ వివరాలు నమోదు చేయలేదు. సైడ్‌బార్‌లో ఎంటర్ చేయండి.")

conn.close()
