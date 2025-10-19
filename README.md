README - Site Farah Therapik
🌸 Description
Site web vitrine pour Farah Therapik, spécialisée en coaching bien-être et art-thérapie pour les mères. Design bohème et élégant avec fonctionnalités interactives.

🚀 Fonctionnalités principales
Pop-up automatique
Délai : S'affiche après 6 secondes

Contenu : Offre spéciale de 20% de réduction

Fonctionnalités :

Formulaire de capture (prénom + email)

Bouton de fermeture fonctionnel

Fond flouté avec overlay

Sections du site
Hero - Présentation principale avec CTA

À propos - Biographie et valeurs

Offres - Coaching individuel, séances, programmes

Ateliers - Événements et formations

Témoignages - Avis clients

Calendrier - Réservation interactive

Contact - Formulaire de contact

🛠️ Personnalisation
Modifier le délai du pop-up
Dans la section <script> :

javascript
// Changer 6000 (6 secondes) par la valeur souhaitée
setTimeout(() => {
    modal.classList.add('show');
}, 2000); // ← 2 secondes
Modifier le contenu du pop-up
Dans la section HTML du modal :

html
<div class="modal-content">
    <h2>🌸 Votre titre ici 🌸</h2>
    <p>Votre message personnalisé...</p>
    <!-- Formulaire personnalisable -->
</div>
Changer les couleurs
Dans :root du CSS :

css
:root {
    --primary: #c9b8a8;    /* Couleur principale */
    --secondary: #8b7355;  /* Couleur secondaire */
    --accent: #d4a574;     /* Couleur d'accent */
}
📱 Responsive
Design adaptatif mobile/desktop

Navigation cachée sur mobile

Grilles flexibles

🔗 Liens externes
Instagram : farah_therapik

Linktree : TherapikLab

Réservations via calendrier interactif

⚡ Installation
Copier le code HTML complet

Coller dans un fichier .html

Ouvrir dans un navigateur

Aucune dépendance externe nécessaire

🎨 Éléments design
Style bohème avec éléments floraux

Animations fluides au scroll

Effets de hover élégants

Palette de couleurs chaleureuses

📞 Support
Pour toute modification avancée, consulter les commentaires dans le code ou adapter selon les besoins spécifiques.

Site prêt à l'emploi - Modifiable facilement sans compétences techniques avancées 🌟
