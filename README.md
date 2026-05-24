# dashboard_SDG_IWRM
SDG 6.5.1 : Degree of Implementation of IWRM in States of Malaysia
[requirement.txt](https://github.com/user-attachments/files/28197278/requirement.txt)
[app.py](https://github.com/user-attachments/files/28197279/app.py)import streamlit as st
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go

# 1. Konfigurasi Laman Web Dashboard
st.set_page_config(
    page_title="Dashboard SDG 6.5.1 IWRM Malaysia",
    page_icon="💧",
    layout="wide"
)

# 2. Pangkalan Data Sebenar (Data terbenam supaya mudah dilancarkan)
data = {
    'Negeri': [
        'Selangor', 'Kedah', 'Melaka', 'Negeri Sembilan', 'Sabah', 
        'Wilayah Persekutuan', 'Johor', 'Terengganu', 'Perak', 
        'Sarawak', 'Perlis', 'Pahang', 'Pulau Pinang', 'Kelantan'
    ],
    'Enabling_Environment': [90.0, 80.0, 90.0, 60.0, 75.0, 75.0, 65.0, 55.0, 67.5, 60.0, 75.0, 47.5, 40.0, 42.5],
    'Institution_Participation': [85.0, 77.5, 62.5, 78.8, 67.5, 67.5, 66.3, 67.5, 61.3, 60.0, 43.8, 51.3, 45.0, 43.8],
    'Instrumentation_Management': [78.0, 70.0, 72.0, 80.0, 64.0, 64.0, 70.0, 66.0, 62.0, 64.0, 64.0, 64.0, 66.0, 64.0],
    'Financing': [70.0, 62.5, 45.0, 42.5, 50.0, 50.0, 45.0, 52.5, 50.0, 45.0, 40.0, 40.0, 40.0, 40.0],
    'Total_Score': [80.8, 72.5, 67.4, 65.3, 64.1, 64.1, 61.6, 60.3, 60.2, 57.3, 55.7, 50.7, 47.8, 47.6],
    'Status': [
        'High', 'High', 'Medium-high', 'Medium-high', 'Medium-high', 
        'Medium-high', 'Medium-high', 'Medium-high', 'Medium-high', 
        'Medium-high', 'Medium-high', 'Medium-low', 'Medium-low', 'Medium-low'
    ]
}

df = pd.DataFrame(data)

# Purata Kebangsaan
avg_total = 61.1
avg_env = 65.9
avg_inst = 62.7
avg_inst_mgmt = 67.7
avg_fin = 48.0

# 3. Rekaan Antara Muka (UI Web)
st.title("💧 Dashboard Eksekutif: Pencapaian IWRM SDG 6.5.1")
st.markdown("### Analisis Prestasi Pengurusan Sumber Air Bersepadu mengikut Negeri (2026)")
st.write("---")

# 4. PAPARAN KAD KPI INTERAKTIF (Web Widgets)
col1, col2, col3, col4 = st.columns(4)
with col1:
    st.metric(label="Purata Skor Negara (Total Score)", value=f"{avg_total} / 100", delta="Medium-High")
with col2:
    st.metric(label="Komponen Terbaik (Nasional)", value=f"{avg_inst_mgmt} / 100", delta="Instrumen Pengurusan", delta_color="normal")
with col3:
    st.metric(label="Jurang Kritikal (Bottleneck)", value=f"{avg_fin} / 100", delta="-Kewangan (Financing)", delta_color="inverse")
with col4:
    st.metric(label="Negeri Tahap 'High' (>71)", value="2 / 14 Negeri", delta="Selangor & Kedah")

st.write("---")

# 5. SUSUN ATUR CARTA INTERAKTIF (Gunakan Tapis/Sidebar jika perlu)
tab1, tab2 = st.tabs(["📊 Pandangan Makro Negara", "🔍 Analisis Spesifik Negeri"])

with tab1:
    left_col, right_col = st.columns(2)
    
    with left_col:
        st.subheader("Skor Keseluruhan mengikut Negeri")
        # Carta Bar Interaktif menggunakan Plotly
        fig1 = px.bar(
            df, x='Total_Score', y='Negeri', color='Status',
            orientation='h', text_auto='.1f',
            color_discrete_map={'High': '#1F4E79', 'Medium-high': '#2E75B6', 'Medium-low': '#E17055'},
            labels={'Total_Score': 'Skor Keseluruhan', 'Negeri': 'Negeri'}
        )
        fig1.add_vline(x=avg_total, line_dash="dash", line_color="red", annotation_text=f"Purata Negara ({avg_total})")
        fig1.update_layout(yaxis={'categoryorder':'total ascending'}, height=500, plot_bgcolor="white")
        st.plotly_chart(fig1, use_container_width=True)

    with right_col:
        st.subheader("Profil Purata Skor Kebangsaan mengikut Komponen")
        comp_df = pd.DataFrame({
            'Komponen': ['Persekitaran Pemudah', 'Institusi & Penyertaan', 'Instrumen Pengurusan', 'Kewangan (Financing)'],
            'Skor': [avg_env, avg_inst, avg_inst_mgmt, avg_fin],
            'Jenis': ['Sokongan', 'Sokongan', 'Terbaik', 'Kritikal']
        })
        fig2 = px.bar(
            comp_df, x='Komponen', y='Skor', color='Jenis', text_auto='.1f',
            color_discrete_map={'Sokongan': '#2E75B6', 'Terbaik': '#1F4E79', 'Kritikal': '#E17055'}
        )
        fig2.update_layout(ylim=[0, 100], height=500, plot_bgcolor="white", showlegend=False)
        st.plotly_chart(fig2, use_container_width=True)

    st.write("---")
    st.subheader("Matriks Diagnostik: Pecahan Skor 4 Komponen Utama")
    
    # Bina Heatmap Interaktif
    heatmap_df = df.set_index('Negeri')[['Enabling_Environment', 'Institution_Participation', 'Instrumentation_Management', 'Financing']]
    heatmap_df.columns = ['Persekitaran Pemudah', 'Institusi & Penyertaan', 'Instrumen Pengurusan', 'Kewangan']
    
    fig3 = px.imshow(
        heatmap_df, text_auto='.1f', aspect="auto",
        color_continuous_scale="Blues", labels=dict(x="Komponen IWRM", y="Negeri", color="Skor")
    )
    st.plotly_chart(fig3, use_container_width=True)

with tab2:
    st.subheader("Pilih Negeri untuk Diagnostik Terperinci")
    sebab_negeri = st.selectbox("Sila pilih satu negeri:", df['Negeri'].unique())
    
    negeri_data = df[df['Negeri'] == sebab_negeri].iloc[0]
    
    st.markdown(f"### Laporan Prestasi: **Negeri {sebab_negeri}** (Kategori: `{negeri_data['Status']}`)")
    
    # Paparkan perbandingan komponen negeri tersebut berbanding negara
    categories = ['Persekitaran Pemudah', 'Institusi & Penyertaan', 'Instrumen Pengurusan', 'Kewangan']
    skor_negeri = [negeri_data['Enabling_Environment'], negeri_data['Institution_Participation'], negeri_data['Instrumentation_Management'], negeri_data['Financing']]
    skor_purata = [avg_env, avg_inst, avg_inst_mgmt, avg_fin]
    
    fig_radar = go.Figure()
    fig_radar.add_trace(go.Scatterpolar(r=skor_negeri, theta=categories, fill='toself', name=f'Skor {sebab_negeri}', line_color='#1F4E79'))
    fig_radar.add_trace(go.Scatterpolar(r=skor_purata, theta=categories, fill='none', name='Purata Kebangsaan', line_color='red', line_dash='dash'))
    
    fig_radar.update_layout(
        polar=dict(radialaxis=dict(visible=True, range=[0, 100])),
        showlegend=True, height=500
    )
    
    c_left, c_right = st.columns([1, 1])
    with c_left:
        st.plotly_chart(fig_radar, use_container_width=True)
    with c_right:
        st.write("#### Ringkasan Skor Komponen:")
        st.info(f"🔹 **Persekitaran Pemudah:** {negeri_data['Enabling_Environment']} / 100 (Purata Nasional: {avg_env})")
        st.info(f"🔹 **Institusi & Penyertaan:** {negeri_data['Institution_Participation']} / 100 (Purata Nasional: {avg_inst})")
        st.info(f"🔹 **Instrumen Pengurusan:** {negeri_data['Instrumentation_Management']} / 100 (Purata Nasional: {avg_inst_mgmt})")
        
        if negeri_data['Financing'] <= 45.0:
            st.error(f"⚠️ **Kewangan (Financing):** {negeri_data['Financing']} / 100 (KRITIKAL - Di bawah paras optimum)")
        else:
            st.success(f"🔹 **Kewangan (Financing):** {negeri_data['Financing']} / 100 (Purata Nasional: {avg_fin})")
            
        st.metric(label=f"SKOR KESELURUHAN (NEGERI {sebab_negeri.upper()})", value=f"{negeri_data['Total_Score']} / 100")
