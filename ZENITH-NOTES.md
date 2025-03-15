// Fonction pour basculer entre les modes clair et sombre
document.getElementById('theme-toggle').addEventListener('click', function() {
    document.body.setAttribute('data-theme', 
        document.body.getAttribute('data-theme') === 'dark' ? 'light' : 'dark');
    
    // Mise à jour du texte du bouton
    const themeText = document.body.getAttribute('data-theme') === 'dark' ? 'Mode clair' : 'Mode sombre';
    this.querySelector('span').textContent = themeText;
});

// Gestionnaires pour les dialogues
document.getElementById('show-versions').addEventListener('click', function() {
    document.getElementById('versions-dialog').classList.add('active');
});

document.getElementById('close-versions').addEventListener('click', function() {
    document.getElementById('versions-dialog').classList.remove('active');
});

document.getElementById('save-file').addEventListener('click', function() {
    document.getElementById('save-dialog').classList.add('active');
});

document.getElementById('cancel-save').addEventListener('click', function() {
    document.getElementById('save-dialog').classList.remove('active');
});

document.getElementById('confirm-save').addEventListener('click', function() {
    document.getElementById('save-dialog').classList.remove('active');
    
    // Afficher la notification
    const notification = document.getElementById('notification');
    notification.classList.add('active');
    
    setTimeout(function() {
        notification.classList.remove('active');
    }, 3000);
});

// Gestionnaires pour les fonctionnalités d'édition de texte
document.getElementById('bold-text').addEventListener