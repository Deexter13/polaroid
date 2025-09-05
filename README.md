<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hermann deexter</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F7FAFC;
        }
        .animated-text {
            opacity: 0;
            transform: translateY(20px);
            animation: fadeInSlideIn 1s forwards;
        }
        .polaroid-card {
            transform: scale(0.95);
            transition: transform 0.3s ease-in-out, box-shadow 0.3s ease-in-out;
            cursor: pointer;
        }
        .polaroid-card:hover {
            transform: scale(1);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        .page {
            display: none;
        }
        .page.active {
            display: block;
        }
        .alert-box {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 1000;
        }
        @keyframes fadeInSlideIn {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
    </style>
</head>
<body class="bg-rose-50 flex items-center justify-center min-h-screen p-4">

<main class="w-full max-w-4xl bg-white shadow-lg rounded-xl p-8 transition-all duration-500">

    <!-- Page d'accueil -->
    <div id="home-page" class="page active text-center">
        <!-- Image of a stack of polaroid photos with warm lighting -->
        <h1 class="text-4xl sm:text-5xl md:text-6xl font-extrabold text-fuchsia-700 mb-4 animated-text" style="animation-delay: 0.1s;">Hermann deexter</h1>
        <p class="text-lg sm:text-xl md:text-2xl text-gray-600 mb-8 animated-text" style="animation-delay: 0.3s;">
            Vos souvenirs les plus précieux, imprimés avec amour.
        </p>
        <div class="flex flex-col sm:flex-row items-center justify-center space-y-4 sm:space-y-0 sm:space-x-8">
            <div class="bg-rose-100 p-6 rounded-xl shadow-md animated-text" style="animation-delay: 0.5s;">
                <p class="text-xl font-semibold text-gray-700">Chaque instant de bonheur, transformé en un polaroid unique.</p>
            </div>
            <div class="bg-rose-100 p-6 rounded-xl shadow-md animated-text" style="animation-delay: 0.7s;">
                <p class="text-xl font-semibold text-gray-700">Délai de livraison : 2 jours seulement.</p>
            </div>
        </div>
        <button id="discover-offers-btn" class="mt-12 px-8 py-3 bg-fuchsia-600 text-white font-bold rounded-full shadow-lg hover:bg-fuchsia-700 transition-colors animated-text" style="animation-delay: 0.9s;">
            Découvrez nos offres
        </button>
    </div>

    <!-- Page des offres -->
    <div id="offers-page" class="page">
        <h2 class="text-3xl font-bold text-center text-gray-800 mb-8">Nos Offres Polaroid</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">

            <!-- Offre 1 -->
            <div class="polaroid-card bg-white p-6 rounded-xl shadow-md flex flex-col items-center text-center">
                <p class="text-2xl font-bold text-fuchsia-600 mb-2">Pack 30 Photos</p>
                <p class="text-4xl font-extrabold text-gray-800 mb-4">3500 fr</p>
                <p class="text-gray-500 mb-4">Idéal pour immortaliser vos petits moments de bonheur.</p>
                <button data-price="3500" data-name="Pack 30 Photos" class="order-btn px-6 py-2 bg-green-500 text-white font-semibold rounded-full hover:bg-green-600 transition-colors">
                    Ajouter au panier
                </button>
            </div>

            <!-- Offre 2 -->
            <div class="polaroid-card bg-white p-6 rounded-xl shadow-md flex flex-col items-center text-center">
                <p class="text-2xl font-bold text-fuchsia-600 mb-2">Pack 50 Photos</p>
                <p class="text-4xl font-extrabold text-gray-800 mb-4">5000 fr</p>
                <p class="text-gray-500 mb-4">Parfait pour vos voyages ou événements spéciaux.</p>
                <button data-price="5000" data-name="Pack 50 Photos" class="order-btn px-6 py-2 bg-green-500 text-white font-semibold rounded-full hover:bg-green-600 transition-colors">
                    Ajouter au panier
                </button>
            </div>

            <!-- Offre 3 -->
            <div class="polaroid-card bg-white p-6 rounded-xl shadow-md flex flex-col items-center text-center">
                <p class="text-2xl font-bold text-fuchsia-600 mb-2">Pack 100 Photos</p>
                <p class="text-4xl font-extrabold text-gray-800 mb-4">10 000 fr</p>
                <p class="text-gray-500 mb-4">La solution complète pour tous vos souvenirs.</p>
                <button data-price="10000" data-name="Pack 100 Photos" class="order-btn px-6 py-2 bg-green-500 text-white font-semibold rounded-full hover:bg-green-600 transition-colors">
                    Ajouter au panier
                </button>
            </div>

            <!-- Offre 4 -->
            <div class="polaroid-card bg-white p-6 rounded-xl shadow-md flex flex-col items-center text-center">
                <p class="text-2xl font-bold text-fuchsia-600 mb-2">Photo Plastifiée</p>
                <p class="text-4xl font-extrabold text-gray-800 mb-4">200 fr / photo</p>
                <p class="text-gray-500 mb-4">Protégez vos photos durablement, une par une.</p>
                <button data-price="200" data-name="Photo Plastifiée" class="order-btn px-6 py-2 bg-green-500 text-white font-semibold rounded-full hover:bg-green-600 transition-colors">
                    Ajouter au panier
                </button>
            </div>
        </div>
    </div>

    <!-- Formulaire de commande -->
    <div id="order-form-page" class="page">
        <h2 class="text-3xl font-bold text-center text-gray-800 mb-8">Informations de Commande</h2>
        <div class="bg-white p-8 rounded-xl shadow-md">
            <div class="mb-6">
                <label for="order-details" class="block text-lg font-medium text-gray-700 mb-2">Votre commande :</label>
                <p id="order-details" class="text-gray-600 text-lg font-bold"></p>
                <p id="order-total" class="text-gray-600 text-lg font-bold"></p>
            </div>
            
            <div class="mb-6">
                <label for="photo-upload" class="block text-sm font-medium text-gray-700">Sélectionnez vos photos (selon l'offre choisie)</label>
                <input type="file" id="photo-upload" multiple accept="image/*" class="mt-1 block w-full px-3 py-2 bg-gray-50 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-fuchsia-500 focus:border-fuchsia-500">
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                <div>
                    <label for="full-name" class="block text-sm font-medium text-gray-700">Nom complet</label>
                    <input type="text" id="full-name" class="mt-1 block w-full px-3 py-2 bg-gray-50 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-fuchsia-500 focus:border-fuchsia-500" required>
                </div>
                <div>
                    <label for="phone-number" class="block text-sm font-medium text-gray-700">Numéro de téléphone (joignable)</label>
                    <input type="tel" id="phone-number" class="mt-1 block w-full px-3 py-2 bg-gray-50 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-fuchsia-500 focus:border-fuchsia-500" required>
                </div>
            </div>
            <div class="mb-6">
                <label for="delivery-location" class="block text-sm font-medium text-gray-700">Lieu de livraison (quartier, ville, repère)</label>
                <textarea id="delivery-location" rows="3" class="mt-1 block w-full px-3 py-2 bg-gray-50 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-fuchsia-500 focus:border-fuchsia-500" required></textarea>
            </div>
            <button id="validate-form-btn" class="w-full px-4 py-3 bg-fuchsia-600 text-white font-bold rounded-lg hover:bg-fuchsia-700 transition-colors">
                Valider et envoyer les photos
            </button>
        </div>
    </div>

    <!-- Page de validation du dépôt -->
    <div id="deposit-page" class="page text-center">
        <h2 class="text-3xl font-bold text-gray-800 mb-8">Paiement du Dépôt de Confirmation</h2>
        <div class="bg-white p-8 rounded-xl shadow-md">
            <p class="text-lg font-medium text-gray-700 mb-4">
                Pour valider votre commande, veuillez effectuer un dépôt de confirmation de <strong class="text-fuchsia-600">2000 fr</strong>.
            </p>
            <div class="mb-6 text-center">
                <p class="text-sm font-semibold text-gray-800 mb-2">Le paiement se fait par Wave au numéro de dépôt :</p>
                <p class="text-2xl font-bold text-fuchsia-600">+225 05 56 82 79 33</p>
            </div>
            <p class="text-gray-500 mb-6">
                Une fois le paiement effectué, cliquez sur le bouton ci-dessous pour confirmer.
            </p>
            <button id="confirm-deposit-btn" class="w-full px-4 py-3 bg-green-500 text-white font-bold rounded-lg hover:bg-green-600 transition-colors">
                J'ai payé, valider ma commande
            </button>
        </div>
    </div>

    <!-- Page de facture et d'envoi WhatsApp -->
    <div id="invoice-page" class="page text-center">
        <div class="bg-green-100 p-8 rounded-xl shadow-md mb-8">
            <h2 class="text-3xl font-bold text-green-700 mb-4">Commande Prise en Charge !</h2>
            <p class="text-lg text-gray-600">
                Vos photos ont été "envoyées" vers notre boîte mail.
            </p>
            <p class="text-lg text-gray-600 mt-2 font-bold">
                Pour que nous puissions lancer l'impression, veuillez nous envoyer la capture d'écran de votre dépôt par WhatsApp.
            </p>
        </div>
        <div class="bg-white p-8 rounded-xl shadow-md mb-6">
            <h3 class="text-2xl font-bold text-gray-800 mb-4">Votre Facture</h3>
            <p class="text-gray-500 mb-4">
                Veuillez faire une capture d'écran de cette facture.
            </p>
            <div id="invoice-details" class="text-left text-gray-700 mb-6 space-y-2">
                <!-- Les détails de la facture seront insérés ici par le JS -->
            </div>
            <button id="download-invoice-btn" class="px-6 py-2 bg-blue-500 text-white font-semibold rounded-full hover:bg-blue-600 transition-colors">
                Télécharger la facture
            </button>
        </div>
        
        <a id="whatsapp-link" href="#" target="_blank" class="inline-flex items-center px-8 py-3 bg-green-500 text-white font-bold rounded-lg shadow-lg hover:bg-green-600 transition-colors space-x-2">
            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.04 2.167c-5.467 0-9.914 4.448-9.914 9.915 0 1.636.435 3.208 1.259 4.606L2.012 21.99l5.637-1.48c1.332.79 2.87 1.206 4.463 1.206h.001c5.467 0 9.915-4.448 9.915-9.915s-4.448-9.914-9.915-9.914zm3.903 14.524c-.066.195-.145.228-.403.228-.276 0-1.428-.517-1.633-.591-.205-.074-.356-.112-.507-.112-.149 0-.256-.037-.417-.186-.149-.149-.374-.403-.549-.623-.175-.22-.35-.516-.525-.792-.175-.275-.35-.22-.525-.111-.174.111-.374.453-.487.581-.112.128-.22.256-.417.476-.195.219-.4.444-.61.649-.21.205-.436.374-.755.487-.319.111-.649.16-.941.037-.306-.111-.649-.403-.941-.83-.292-.426-.649-1.026-.649-1.928 0-.902.518-1.349.692-1.524.175-.174.37-.319.497-.476.128-.157.186-.299.256-.475.074-.174.037-.32-.074-.475-.111-.15-.299-.403-.453-.591-.15-.186-.319-.426-.453-.664-.134-.239-.037-.426.074-.61.111-.186.299-.453.453-.623.15-.175.299-.35.453-.525.15-.175.299-.35.402-.525.112-.174.22-.37.337-.59.112-.219.195-.47.228-.623.037-.15-.022-.299-.111-.518-.089-.22-.649-1.543-.889-2.105-.24-.563-.48-.525-.675-.525-.195 0-.417-.008-.61-.008-.195 0-.525.074-.83.37-.306.299-1.168 1.144-1.168 2.808 0 1.664 1.196 3.257 1.349 3.444.15.186 2.368 3.516 5.86 5.035.864.387 1.543.591 2.062.748.749.22.889.195 1.258.111.37-.083 1.196-.499 1.36-.975.164-.475.164-.888.111-.975-.053-.089-.195-.15-.403-.256z"/>
            </svg>
            <span>Confirmer le paiement par WhatsApp</span>
        </a>
    </div>

    <!-- Boîte d'alerte simulée -->
    <div id="alert-box" class="alert-box bg-red-500 text-white p-4 rounded-lg shadow-xl max-w-sm text-center">
        <p id="alert-message"></p>
        <button id="close-alert-btn" class="mt-2 px-4 py-1 bg-red-700 rounded-md">OK</button>
    </div>

</main>

<script>
    // Variables globales
    let selectedOffer = null;
    let selectedPhotosCount = 0;
    let totalOrderAmount = 0;
    const depositAmount = 2000;
    const whatsappNumber = "2250556827933"; // Numéro de téléphone WhatsApp sans espaces ni symboles

    // Références des pages et boutons
    const homePage = document.getElementById('home-page');
    const offersPage = document.getElementById('offers-page');
    const orderFormPage = document.getElementById('order-form-page');
    const depositPage = document.getElementById('deposit-page');
    const invoicePage = document.getElementById('invoice-page');

    const discoverOffersBtn = document.getElementById('discover-offers-btn');
    const orderButtons = document.querySelectorAll('.order-btn');
    const validateFormBtn = document.getElementById('validate-form-btn');
    const confirmDepositBtn = document.getElementById('confirm-deposit-btn');
    const downloadInvoiceBtn = document.getElementById('download-invoice-btn');
    const whatsappLink = document.getElementById('whatsapp-link');

    // Références du formulaire et de la facture
    const orderDetails = document.getElementById('order-details');
    const orderTotal = document.getElementById('order-total');
    const photoUploadInput = document.getElementById('photo-upload');
    const fullNameInput = document.getElementById('full-name');
    const phoneNumberInput = document.getElementById('phone-number');
    const deliveryLocationInput = document.getElementById('delivery-location');
    const invoiceDetails = document.getElementById('invoice-details');
    const alertBox = document.getElementById('alert-box');
    const alertMessage = document.getElementById('alert-message');
    const closeAlertBtn = document.getElementById('close-alert-btn');

    // Fonction pour afficher une page
    function showPage(pageId) {
        const pages = document.querySelectorAll('.page');
        pages.forEach(page => page.classList.remove('active'));
        document.getElementById(pageId).classList.add('active');
    }

    // Fonction pour afficher l'alerte
    function showAlert(message) {
        alertMessage.textContent = message;
        alertBox.style.display = 'block';
    }

    // Événements
    discoverOffersBtn.addEventListener('click', () => {
        showPage('offers-page');
    });

    orderButtons.forEach(button => {
        button.addEventListener('click', (event) => {
            const price = parseInt(event.target.dataset.price);
            const name = event.target.dataset.name;
            selectedOffer = { price, name };
            
            orderDetails.textContent = `Offre : ${selectedOffer.name}`;
            orderTotal.textContent = `Prix : ${selectedOffer.price} fr`;

            if(selectedOffer.name.includes("Plastifiée")) {
                orderTotal.textContent = `Prix par photo : ${selectedOffer.price} fr`;
            }
            
            showPage('order-form-page');
        });
    });

    photoUploadInput.addEventListener('change', (event) => {
        selectedPhotosCount = event.target.files.length;
        if(selectedOffer.name.includes("Plastifiée")) {
            totalOrderAmount = selectedPhotosCount * selectedOffer.price;
            orderTotal.textContent = `Prix total pour ${selectedPhotosCount} photo(s) : ${totalOrderAmount} fr`;
        } else {
            totalOrderAmount = selectedOffer.price;
        }
    });

    validateFormBtn.addEventListener('click', () => {
        // Validation des champs du formulaire
        if (fullNameInput.value.trim() === '' || phoneNumberInput.value.trim() === '' || deliveryLocationInput.value.trim() === '') {
            showAlert("Veuillez remplir toutes les informations requises.");
            return;
        }

        // Validation du nombre de photos
        const photoCounts = {
            'Pack 30 Photos': 30,
            'Pack 50 Photos': 50,
            'Pack 100 Photos': 100
        };
        
        if (selectedOffer.name.includes("Plastifiée")) {
            if (selectedPhotosCount === 0) {
                showAlert("Veuillez sélectionner au moins une photo pour l'offre Photo Plastifiée.");
                return;
            }
        } else {
            const expectedCount = photoCounts[selectedOffer.name];
            if (selectedPhotosCount !== expectedCount) {
                showAlert(`Veuillez sélectionner exactement ${expectedCount} photos pour le ${selectedOffer.name}.`);
                return;
            }
        }
        
        showPage('deposit-page');
    });

    confirmDepositBtn.addEventListener('click', () => {
        // Calcul du solde restant
        const remainingBalance = totalOrderAmount - depositAmount;

        // Générer le contenu de la facture
        const orderNumber = Math.floor(Math.random() * 1000000);
        const transactionNumber = `WAVE${Math.floor(Math.random() * 1000000000)}`;

        invoiceDetails.innerHTML = `
            <p><strong>Numéro de commande :</strong> #${orderNumber}</p>
            <p><strong>Détails de l'offre :</strong> ${selectedOffer.name}</p>
            <p><strong>Nombre de photos :</strong> ${selectedPhotosCount}</p>
            <p><strong>Montant total de la commande :</strong> ${totalOrderAmount} fr</p>
            <p><strong>Dépôt payé :</strong> <span class="text-green-600 font-bold">${depositAmount} fr</span></p>
            <p><strong>Solde restant à la livraison :</strong> <span class="text-rose-600 font-bold">${remainingBalance} fr</span></p>
            <p><strong>Numéro de transaction Wave :</strong> ${transactionNumber}</p>
            <p><strong>Nom complet :</strong> ${fullNameInput.value}</p>
            <p><strong>Numéro de téléphone :</strong> ${phoneNumberInput.value}</p>
            <p><strong>Lieu de livraison :</strong> ${deliveryLocationInput.value}</p>
            <p><strong>Délai de livraison :</strong> 2 jours</p>
        `;

        // Construire le message WhatsApp
        const whatsappMessage = encodeURIComponent(
            `Bonjour Hermann deexter, ma commande est la #${orderNumber}. Voici la capture de mon dépôt pour le traitement.`
        );
        whatsappLink.href = `https://wa.me/${whatsappNumber}?text=${whatsappMessage}`;
        
        showPage('invoice-page');
    });

    downloadInvoiceBtn.addEventListener('click', () => {
        const remainingBalance = totalOrderAmount - depositAmount;
        const invoiceContent = `
Facture Hermann deexter

Numéro de commande : #${document.getElementById('invoice-details').querySelector('p:nth-child(1)').textContent.replace('Numéro de commande : #', '')}
Détails de l'offre : ${selectedOffer.name}
Nombre de photos : ${selectedPhotosCount}
Montant total de la commande : ${totalOrderAmount} fr
Dépôt payé : ${depositAmount} fr
Solde restant à la livraison : ${remainingBalance} fr
Numéro de transaction Wave : ${document.getElementById('invoice-details').querySelector('p:nth-child(7)').textContent.replace('Numéro de transaction Wave : ', '')}
Nom complet : ${fullNameInput.value}
Numéro de téléphone : ${phoneNumberInput.value}
Lieu de livraison : ${deliveryLocationInput.value}
Délai de livraison : 2 jours
        `;

        const blob = new Blob([invoiceContent], { type: 'text/plain;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'facture-hermann-deexter.txt';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
    });

    closeAlertBtn.addEventListener('click', () => {
        alertBox.style.display = 'none';
    });
</script>

</body>
</html>
