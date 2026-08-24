# predict-fifa
Mon prédicteur de paris e-sport FIFA basé sur la loi de Poisson
streamlit
numpy
scipy
import streamlit as st
import numpy as np
from scipy.stats import poisson

st.title("⚽ Préducteur FIFA : Pair / Impair")
st.write("Entrez l'historique des derniers buts des deux équipes pour analyser la tendance.")

# Saisie des données sur l'interface
col1, col2 = st.columns(2)

with col1:
    st.subheader("Équipe A")
    saisie_a = st.text_input("Buts récents (séparés par des virgules)", "3, 4, 2, 5, 1, 3, 4")

with col2:
    st.subheader("Équipe B")
    saisie_b = st.text_input("Buts récents (séparés par des virgules)", "2, 1, 4, 3, 3, 2, 5")

# Bouton pour lancer le calcul
if st.button("Lancer la prédiction"):
    try:
        # Conversion du texte en liste de nombres
        team_a_historique = [int(x.strip()) for x in saisie_a.split(",")]
        team_b_historique = [int(x.strip()) for x in saisie_b.split(",")]
        
        lambda_a = sum(team_a_historique) / len(team_a_historique)
        lambda_b = sum(team_b_historique) / len(team_b_historique)
        
        prob_pair = 0.0
        prob_impair = 0.0
        max_buts = 6

        for i in range(max_buts + 1):
            for j in range(max_buts + 1):
                p = poisson.pmf(i, lambda_a) * poisson.pmf(j, lambda_b)
                total_buts = i + j
                if total_buts % 2 == 0:
                    prob_pair += p
                else:
                    prob_impair += p
                    
        total_prob = prob_pair + prob_impair
        p_pair = (prob_pair / total_prob) * 100
        p_impair = (prob_impair / total_prob) * 100
        
        prediction = "PAIR" if p_pair > p_impair else "Confiance Pair"
        confiance = max(p_pair, p_impair)
        
        # Affichage des résultats
        st.divider()
        st.subheader("Résultats de l'analyse :")
        st.metric(label="Probabilité PAIR", value=f"{p_pair:.2f}%")
        st.metric(label="Probabilité IMPAIR", value=f"{p_impair:.2f}%")
        
        if p_pair > p_impair:
            st.success(్రిconseil : Miser sur **PAIR** (Confiance : {confiance:.2f}%)")
        else:
            st.success(్రిconseil : Miser sur **IMPAIR** (Confiance : {confiance:.2f}%)")
            
    except Exception as e:
        st.error(f"Erreur dans le format des données. Assurez-vous d'entrer des chiffres séparés par des virgules. Détail : {e}")
        
