

import streamlit as st

# Page Configuration
st.set_page_config(
    page_title="BMI Calculator",
    page_icon="⚖️",
    layout="centered"
)

# Title
st.title("⚖️ BMI Calculator")
st.write("Calculate your Body Mass Index (BMI).")

st.divider()

# User Inputs
st.subheader("Enter Your Details")

weight = st.number_input(
    "Weight (kg)",
    min_value=1.0,
    max_value=300.0,
    value=70.0,
    step=0.5
)

height = st.number_input(
    "Height (cm)",
    min_value=50.0,
    max_value=250.0,
    value=170.0,
    step=0.5
)

# Calculate BMI
if st.button("Calculate BMI", use_container_width=True):

    height_m = height / 100

    bmi = weight / (height_m ** 2)

    st.divider()
    st.subheader("Your Results")

    st.metric("Your BMI", f"{bmi:.2f}")

    # BMI Categories for adults
    if bmi < 18.5:
        category = "Below adult reference range"
        st.info(category)

    elif bmi < 25:
        category = "Within adult reference range"
        st.success(category)

    elif bmi < 30:
        category = "Above adult reference range"
        st.warning(category)

    else:
        category = "Well above adult reference range"
        st.error(category)

    st.caption(
        "BMI is a screening measure, not a diagnosis. "
        "Adult BMI categories are not appropriate for children "
        "and teenagers, who need age- and sex-specific interpretation."
    )

st.divider()

st.caption("BMI Calculator | Built with Python and Streamlit")
