# frontend/streamlit_chat.py
import streamlit as st
import requests
import os

BACKEND = os.getenv("BACKEND_URL", "http://localhost:8000")

st.title("ERPGenie — Prototype Chat")

user = st.text_input("User (for logs)", value="local_user")
msg = st.text_input("Message")

if st.button("Send"):
    if not msg.strip():
        st.warning("Enter a message.")
    else:
        payload = {"user": user, "message": msg}
        r = requests.post(f"{BACKEND}/chat", json=payload, timeout=20)
        if r.ok:
            st.success("Reply:")
            st.write(r.json().get("reply"))
        else:
            st.error(f"Error: {r.status_code} {r.text}")

if st.button("Show logs"):
    r = requests.get(f"{BACKEND}/logs")
    if r.ok:
        logs = r.json().get("logs", [])
        for l in logs[:20]:
            st.write(f"[{l['ts']}] {l['user']}: {l['message']} → {l['response']}")
    else:
        st.error("Failed to fetch logs.")
