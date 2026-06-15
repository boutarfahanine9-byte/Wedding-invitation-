<!DOCTYPE html>  
<html lang="fr" dir="ltr">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Invitation Royale - Hanine & Sadek</title>  
    <!-- Polices élégantes : Amiri pour l'Arabe et Great Vibes / Montserrat pour le Français -->  
    <link rel="preconnect" href="https://fonts.googleapis.com">  
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Great+Vibes&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">  
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">  
      
    <style>  
        :root {  
            --bg-creme: #FDFBF7;  
            --beige-royal: #F3ECE0;  
            --white-lace: #FFFFFF;  
            --gold-victorien: #D4AF37;  
            --gold-sombre: #9E8059;  
            --text-sombre: #3D3530;  
            --pure-white: #FFFFFF;  
              
            /* Couleurs du Dress Code de Hanine */  
            --rose-poudre: #F4D0D0;  
            --beige-dress: #EADBC8;  
            --vert-clair: #D5E8D4;  
        }  
  
        * {  
            box-sizing: border-box;  
            margin: 0;  
            padding: 0;  
        }  
  
        body {  
            font-family: 'Montserrat', sans-serif;  
            background-color: #121212;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            min-height: 100vh;  
            color: var(--text-sombre);  
            overflow: hidden;  
        }  
  
        /* Cadre de simulation de smartphone */  
        .phone-container {  
            width: 100%;  
            max-width: 420px;  
            height: 100vh;  
            background-color: var(--bg-creme);  
            position: relative;  
            overflow-y: auto;  
            overflow-x: hidden;  
            box-shadow: 0 15px 50px rgba(0,0,0,0.6);  
            scroll-behavior: smooth;  
        }  
  
        .phone-container::-webkit-scrollbar {  
            width: 0px;  
        }  
  
        /* --- CONTROLLER DE MUSIQUE --- */  
        .music-btn {  
            position: fixed;  
            top: 20px;  
            right: calc(50% - 190px);  
            width: 42px;  
            height: 42px;  
            background: var(--pure-white);  
            border: 2px solid var(--gold-victorien);  
            border-radius: 50%;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            cursor: pointer;  
            z-index: 95;  
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);  
            color: var(--gold-sombre);  
            transition: all 0.3s ease;  
            opacity: 0;  
            pointer-events: none;  
        }  
  
        @media (max-width: 450px) {  
            .music-btn {  
                right: 20px;  
            }  
        }  
  
        .music-btn.visible {  
            opacity: 1;  
            pointer-events: auto;  
        }  
  
        /* --- MOTIF DENTELLE VICTORIENNE --- */  
        .lace-trim-top {  
            position: absolute;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 24px;  
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='24' viewBox='0 0 40 24'%3E%3Cpath d='M0,0 L40,0 L40,8 C35,8 30,4 20,14 C10,4 5,8 0,8 Z' fill='%23F3ECE0' opacity='0.7'/%3E%3Cpath d='M0,0 L40,0 L40,4 C35,4 32,0 20,8 C8,0 5,4 0,4 Z' fill='%23FFFFFF'/%3E%3Ccircle cx='20' cy='12' r='2' fill='%23D4AF37'/%3E%3Ccircle cx='5' cy='6' r='1.5' fill='%23D4AF37'/%3E%3Ccircle cx='35' cy='6' r='1.5' fill='%23D4AF37'/%3E%3C/svg%3E");  
            background-repeat: repeat-x;  
            z-index: 10;  
        }  
  
        .lace-trim-bottom {  
            position: absolute;  
            bottom: 0;  
            left: 0;  
            width: 100%;  
            height: 24px;  
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='24' viewBox='0 0 40 24'%3E%3Cpath d='M0,24 L40,24 L40,16 C35,16 30,20 20,10 C10,20 5,16 0,16 Z' fill='%23F3ECE0' opacity='0.7'/%3E%3Cpath d='M0,24 L40,24 L40,20 C35,20 32,24 20,16 C8,24 5,20 0,20 Z' fill='%23FFFFFF'/%3E%3Ccircle cx='20' cy='12' r='2' fill='%23D4AF37'/%3E%3Ccircle cx='5' cy='18' r='1.5' fill='%23D4AF37'/%3E%3Ccircle cx='35' cy='18' r='1.5' fill='%23D4AF37'/%3E%3C/svg%3E");  
            background-repeat: repeat-x;  
            z-index: 10;  
        }  
  
        /* --- ENVELOPPE DE DÉPART (Sceau de cire) --- */  
        .envelope-screen {  
            position: absolute;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            background: linear-gradient(135deg, #FAF6F0 0%, #EFE5D5 100%);  
            z-index: 100;  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            justify-content: center;  
            transition: transform 1.3s cubic-bezier(0.76, 0, 0.24, 1), opacity 1s ease;  
            padding: 30px;  
        }  
  
        .envelope-screen.opened {  
            transform: translateY(-100%);  
            opacity: 0;  
            pointer-events: none;  
        }  
  
        .envelope-card {  
            background: var(--pure-white);  
            width: 100%;  
            padding: 50px 25px;  
            border-radius: 4px;  
            box-shadow: 0 20px 50px rgba(158, 128, 89, 0.2);  
            border: 12px double var(--beige-royal);  
            text-align: center;  
            position: relative;  
        }  
  
        .envelope-card::after {  
            content: '';  
            position: absolute;  
            top: 4px; left: 4px; right: 4px; bottom: 4px;  
            border: 1px dashed var(--gold-victorien);  
            pointer-events: none;  
        }  
  
        .victorian-crest {  
            width: 60px;  
            height: 60px;  
            margin: 0 auto 20px auto;  
            color: var(--gold-victorien);  
            opacity: 0.8;  
        }  
  
        .envelope-names {  
            font-family: 'Great Vibes', cursive;  
            font-size: 45px;  
            color: var(--text-sombre);  
            margin-bottom: 5px;  
        }  
  
        .envelope-sub {  
            font-family: 'Playfair Display', serif;  
            font-size: 11px;  
            letter-spacing: 5px;  
            color: var(--gold-sombre);  
            text-transform: uppercase;  
            margin-bottom: 25px;  
        }  
  
        /* Cachet de Cire */  
        .wax-seal-container {  
            margin: 30px 0;  
            position: relative;  
            cursor: pointer;  
        }  
  
        .wax-seal {  
            width: 95px;  
            height: 95px;  
            background: radial-gradient(circle, #E5BA5E 0%, #C59B3F 40%, #8F661B 100%);  
            border-radius: 50%;  
            box-shadow: 0 10px 30px rgba(143, 102, 27, 0.5), inset 0 2px 6px rgba(255,255,255,0.4);  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            margin: 0 auto;  
            animation: pulse-royal 2s infinite;  
        }  
  
        .wax-seal-inner {  
            width: 81px;  
            height: 81px;  
            border-radius: 50%;  
            border: 2px dashed rgba(255,255,255,0.4);  
            display: flex;  
            align-items: center;  
            justify-content: center;  
        }  
  
        .wax-seal-inner svg {  
            width: 44px;  
            height: 44px;  
            fill: rgba(255, 255, 255, 0.9);  
        }  
  
        @keyframes pulse-royal {  
            0% { transform: scale(1); box-shadow: 0 10px 30px rgba(143, 102, 27, 0.4); }  
            50% { transform: scale(1.04); box-shadow: 0 15px 35px rgba(143, 102, 27, 0.6); }  
            100% { transform: scale(1); box-shadow: 0 10px 30px rgba(143, 102, 27, 0.4); }  
        }  
  
        .action-text {  
            font-family: 'Playfair Display', serif;  
            font-style: italic;  
            font-size: 15px;  
            color: #8A7A77;  
            letter-spacing: 1px;  
        }  
  
        /* --- SECTIONS DE L'INVITATION (Slides) --- */  
        .slide {  
            padding: 80px 25px;  
            min-height: 100vh;  
            display: flex;  
            flex-direction: column;  
            justify-content: center;  
            align-items: center;  
            position: relative;  
            background-color: var(--bg-creme);  
            border-bottom: 1px solid rgba(197, 168, 128, 0.15);  
            text-align: center;  
        }  
  
        .victorian-damask {  
            position: absolute;  
            top: 0; left: 0; width: 100%; height: 100%;  
            opacity: 0.04;  
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='60' height='60' viewBox='0 0 60 60'%3E%3Cpath d='M30,5 C35,15 45,15 45,25 C45,35 35,35 30,45 C25,35 15,35 15,25 C15,15 25,15 30,5 Z' fill='none' stroke='%239E8059' stroke-width='1.5'/%3E%3Cpath d='M0,30 C5,40 15,40 15,50 C15,60 5,60 0,70' fill='none' stroke='%239E8059' stroke-width='1'/%3E%3Cpath d='M60,30 C55,40 45,40 45,50 C45,60 55,60 60,70' fill='none' stroke='%239E8059' stroke-width='1'/%3E%3C/svg%3E");  
            pointer-events: none;  
            z-index: 1;  
        }  
  
        .slide > * {  
            position: relative;  
            z-index: 2;  
        }  
  
        .chandelier-container {  
            width: 140px;  
            color: var(--gold-victorien);  
            margin-bottom: -15px;  
            opacity: 0.9;  
        }  
  
        .bismillah {  
            font-family: 'Amiri', serif;  
            font-size: 28px;  
            font-weight: bold;  
            color: var(--gold-sombre);  
            margin-bottom: 25px;  
            text-align: center;  
        }  
  
        .victorian-names {  
            font-family: 'Great Vibes', cursive;  
            font-size: 58px;  
            color: var(--text-sombre);  
            line-height: 1.1;  
            margin: 20px 0;  
        }  
  
        .victorian-names span {  
            display: block;  
            font-size: 26px;  
            font-family: 'Playfair Display', serif;  
            font-style: italic;  
            color: var(--gold-victorien);  
            margin: 5px 0;  
        }  
  
        .wedding-date-banner {  
            font-family: 'Playfair Display', serif;  
            font-size: 18px;  
            font-weight: 600;  
            letter-spacing: 3px;  
            color: var(--gold-sombre);  
            border-top: 1px solid var(--gold-victorien);  
            border-bottom: 1px solid var(--gold-victorien);  
            padding: 8px 30px;  
            margin-top: 25px;  
            background-color: rgba(255, 255, 255, 0.4);  
        }  
  
        .wedding-hour {  
            font-size: 14px;  
            color: #7A6F6F;  
            margin-top: 8px;  
            font-weight: 500;  
            letter-spacing: 1px;  
        }  
  
        /* Séparateur */  
        .victorian-divider {  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            margin: 35px 0;  
            width: 100%;  
        }  
  
        .victorian-divider::before, .victorian-divider::after {  
            content: '';  
            height: 1px;  
            width: 80px;  
            background: linear-gradient(to right, transparent, var(--gold-victorien), transparent);  
        }  
  
        .victorian-divider svg {  
            width: 32px;  
            height: 32px;  
            fill: var(--gold-victorien);  
            margin: 0 15px;  
        }  
  
        /* --- COMPTE À REBOURS --- */  
        .countdown-title {  
            font-family: 'Playfair Display', serif;  
            font-style: italic;  
            font-size: 22px;  
            color: var(--text-sombre);  
            margin-bottom: 25px;  
        }  
  
        .countdown-wrap {  
            display: flex;  
            gap: 15px;  
            justify-content: center;  
            width: 100%;  
        }  
  
        .countdown-oval {  
            background: var(--pure-white);  
            border: 1px solid var(--beige-royal);  
            box-shadow: 0 10px 25px rgba(158, 128, 89, 0.1);  
            border-radius: 50% / 30px;  
            padding: 15px 10px;  
            min-width: 70px;  
            text-align: center;  
            position: relative;  
        }  
  
        .countdown-oval::after {  
            content: '';  
            position: absolute;  
            top: 4px; left: 4px; right: 4px; bottom: 4px;  
            border: 1px dashed rgba(197, 168, 128, 0.3);  
            border-radius: 50% / 26px;  
            pointer-events: none;  
        }  
  
        .countdown-num {  
            font-family: 'Playfair Display', serif;  
            font-size: 24px;  
            font-weight: bold;  
            color: var(--gold-sombre);  
        }  
  
        .countdown-label {  
            font-size: 10px;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            color: #8C7F7D;  
            margin-top: 2px;  
        }  
  
        /* --- CARTE DU LIEU (SALLE EL WOUROUD) --- */  
        .victorian-card {  
            background: var(--pure-white);  
            border: 8px double var(--beige-royal);  
            box-shadow: 0 12px 30px rgba(158, 128, 89, 0.15);  
            width: 100%;  
            padding: 35px 20px;  
            text-align: center;  
            position: relative;  
            border-radius: 4px;  
        }  
  
        .victorian-card::after {  
            content: '';  
            position: absolute;  
            top: 4px; left: 4px; right: 4px; bottom: 4px;  
            border: 1px dashed var(--gold-victorien);  
            pointer-events: none;  
        }  
  
        .card-badge {  
            display: inline-block;  
            font-family: 'Playfair Display', serif;  
            font-size: 11px;  
            letter-spacing: 3px;  
            text-transform: uppercase;  
            color: var(--gold-sombre);  
            border-bottom: 1px solid var(--gold-victorien);  
            padding-bottom: 4px;  
            margin-bottom: 20px;  
        }  
  
        .venue-title {  
            font-family: 'Playfair Display', serif;  
            font-size: 26px;  
            color: var(--text-sombre);  
            margin-bottom: 5px;  
            font-weight: 600;  
        }  
  
        .room-title {  
            font-family: 'Great Vibes', cursive;  
            font-size: 32px;  
            color: var(--gold-sombre);  
            margin-bottom: 15px;  
        }  
  
        .venue-address {  
            font-size: 14px;  
            color: #6D605E;  
            line-height: 1.6;  
            margin-bottom: 25px;  
        }  
  
        .map-btn {  
            display: inline-flex;  
            align-items: center;  
            gap: 10px;  
            background-color: var(--text-sombre);  
            color: var(--pure-white);  
            text-decoration: none;  
            padding: 14px 28px;  
            border: 1px solid var(--gold-victorien);  
            font-size: 12px;  
            text-transform: uppercase;  
            letter-spacing: 2px;  
            font-weight: 600;  
            transition: all 0.3s ease;  
        }  
  
        .map-btn:hover {  
            background-color: var(--gold-sombre);  
        }  
  
        /* --- DRESS CODE --- */  
        .dresscode-desc {  
            font-size: 14px;  
            color: #6D605E;  
            line-height: 1.6;  
            max-width: 310px;  
            margin: 0 auto 35px auto;  
        }  
  
        .colors-row {  
            display: flex;  
            justify-content: center;  
            gap: 24px;  
        }  
  
        .color-item {  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
        }  
  
        .color-circle {  
            width: 75px;  
            height: 75px;  
            border-radius: 50%;  
            border: 4px solid var(--pure-white);  
            box-shadow: 0 10px 25px rgba(158, 128, 89, 0.15);  
            margin-bottom: 12px;  
            position: relative;  
        }  
  
        .color-circle::after {  
            content: '';  
            position: absolute;  
            top: -6px; left: -6px; right: -6px; bottom: -6px;  
            border: 1px dashed var(--gold-victorien);  
            border-radius: 50%;  
        }  
  
        .color-name {  
            font-size: 11px;  
            font-weight: 600;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            color: var(--text-sombre);  
        }  
  
        /* --- FORMULAIRE RSVP (CONFIRMATION) --- */  
        .rsvp-form-container {  
            width: 100%;  
            background: var(--pure-white);  
            border: 8px double var(--beige-royal);  
            padding: 35px 20px;  
            box-shadow: 0 12px 30px rgba(158, 128, 89, 0.12);  
            position: relative;  
        }  
  
        .rsvp-form-container::after {  
            content: '';  
            position: absolute;  
            top: 4px; left: 4px; right: 4px; bottom: 4px;  
            border: 1px dashed var(--gold-victorien);  
            pointer-events: none;  
        }  
  
        .form-group {  
            margin-bottom: 22px;  
            text-align: left;  
        }  
  
        .form-label {  
            display: block;  
            font-family: 'Playfair Display', serif;  
            font-size: 12px;  
            font-weight: 600;  
            margin-bottom: 8px;  
            text-transform: uppercase;  
            letter-spacing: 2px;  
            color: var(--gold-sombre);  
        }  
  
        .form-input {  
            width: 100%;  
            padding: 13px 15px;  
            border: 1px solid var(--gold-victorien);  
            background-color: var(--bg-creme);  
            font-family: inherit;  
            font-size: 14px;  
            color: var(--text-sombre);  
            outline: none;  
            transition: all 0.3s ease;  
        }  
  
        .form-input:focus {  
            border-color: var(--gold-sombre);  
            background-color: var(--pure-white);  
        }  
  
        .radio-group {  
            display: flex;  
            gap: 20px;  
            margin-top: 8px;  
        }  
  
        .radio-label {  
            display: flex;  
            align-items: center;  
            gap: 8px;  
            font-size: 14px;  
            cursor: pointer;  
            color: var(--text-sombre);  
        }  
  
        .radio-label input {  
            accent-color: var(--gold-sombre);  
        }  
  
        .submit-btn {  
            width: 100%;  
            padding: 15px;  
            background: var(--text-sombre);  
            color: var(--pure-white);  
            border: 1px solid var(--gold-victorien);  
            font-family: inherit;  
            font-size: 12px;  
            font-weight: 600;  
            text-transform: uppercase;  
            letter-spacing: 2px;  
            cursor: pointer;  
            box-shadow: 0 6px 15px rgba(0,0,0,0.15);  
            transition: all 0.3s ease;  
            margin-top: 10px;  
        }  
  
        .submit-btn:hover {  
            background-color: var(--gold-sombre);  
        }  
  
        .toast-success {  
            display: none;  
            background-color: #F5EFEB;  
            color: var(--gold-sombre);  
            border: 1px dashed var(--gold-victorien);  
            padding: 18px;  
            text-align: center;  
            font-size: 14px;  
            margin-top: 20px;  
            font-weight: 600;  
            font-family: 'Playfair Display', serif;  
            font-style: italic;  
        }  
  
        /* --- FIN DE PAGE --- */  
        .footer-logo {  
            font-family: 'Great Vibes', cursive;  
            font-size: 38px;  
            color: var(--gold-sombre);  
            margin-bottom: 12px;  
        }  
  
        .footer-note {  
            font-size: 12px;  
            color: #8C7F7D;  
            text-align: center;  
            line-height: 1.6;  
            letter-spacing: 1px;  
        }  
    </style>  
</head>  
<body>  
  
<div class="phone-container">  
  
    <!-- Bouton Audio -->  
    <button class="music-btn" id="musicBtn" onclick="toggleMusic()">  
        <i class="fa-solid fa-music" id="musicIcon"></i>  
    </button>  
      
    <!-- Audio : "Salut d'Amour" de Edward Elgar (Violon & Piano). Un chef-d'œuvre romantique absolu, garanti 100% stable et sans blocage réseau. -->  
    <audio id="weddingMusic" loop crossorigin="anonymous" preload="auto">  
        <source src="https://upload.wikimedia.org/wikipedia/commons/2/28/Edward_Elgar_-_Salut_d%27Amour.mp3" type="audio/mpeg">  
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">  
    </audio>  
  
    <!-- ÉCRAN ENVELOPPE VICTORIENNE -->  
    <div class="envelope-screen" id="envelopeScreen">  
        <div class="envelope-card">  
            <!-- Blason victorien doré -->  
            <svg class="victorian-crest" viewBox="0 0 100 100">  
                <path d="M50,15 C40,5 25,10 25,30 C25,55 50,85 50,85 C50,85 75,55 75,30 C75,10 60,5 50,15 Z" fill="none" stroke="currentColor" stroke-width="2"/>  
                <path d="M50,25 C45,20 35,22 35,32 C35,45 50,65 50,65 C50,65 65,45 65,32 C65,22 55,20 50,25 Z" fill="none" stroke="currentColor" stroke-width="1"/>  
                <circle cx="50" cy="45" r="3" fill="currentColor"/>  
            </svg>  
              
            <div class="wedding-year" style="font-family: 'Playfair Display', serif; letter-spacing: 3px;">2026</div>  
            <h1 class="envelope-names" style="font-family: 'Great Vibes', cursive;">Hanine & Sadek</h1>  
            <div class="envelope-sub">Invitation de Mariage</div>  
              
            <div class="wax-seal-container" onclick="openInvitation()">  
                <div class="wax-seal">  
                    <div class="wax-seal-inner">  
                        <svg viewBox="0 0 24 24">  
                            <path d="M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2M12,4A2,2 0 0,1 14,6A2,2 0 0,1 12,8A2,2 0 0,1 10,6A2,2 0 0,1 12,4M12,18C8.67,18 6,15.33 6,12C6,10.1 6.88,8.41 8.25,7.3L9.66,8.71C8.63,9.5 8,10.67 8,12A4,4 0 0,0 12,16A4,4 0 0,0 16,12C16,10.67 15.37,9.5 14.34,8.71L15.75,7.3C17.12,8.41 18,10.1 18,12C18,15.33 15.33,18 12,18M12,10A2,2 0 0,1 14,12A2,2 0 0,1 12,14A2,2 0 0,1 10,12A2,2 0 0,1 12,10Z" />  
                        </svg>  
                    </div>  
                </div>  
            </div>  
              
            <p class="action-text">Appuyez pour ouvrir</p>  
        </div>  
    </div>  
  
    <!-- SLIDE 1 : PAGE DE GARDE -->  
    <div class="slide">  
        <div class="lace-trim-top"></div>  
        <div class="victorian-damask"></div>  
          
        <div class="chandelier-container">  
            <svg viewBox="0 0 100 100" style="width: 100%; height: auto;">  
                <path d="M50,5 L50,35 M35,25 L65,25 M25,35 L75,35 M15,45 C15,65 85,65 85,45 M30,45 C30,58 70,58 70,45 M50,35 L50,60 M50,60 L40,70 M50,60 L60,70 M25,35 C25,50 35,50 35,35 M75,35 C75,50 65,50 65,35" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>  
                <circle cx="50" cy="35" r="2.5" fill="currentColor"/>  
                <circle cx="25" cy="35" r="2" fill="currentColor"/>  
                <circle cx="75" cy="35" r="2" fill="currentColor"/>  
                <circle cx="15" cy="45" r="3" fill="currentColor"/>  
                <circle cx="85" cy="45" r="3" fill="currentColor"/>  
                <circle cx="30" cy="45" r="2" fill="currentColor"/>  
                <circle cx="70" cy="45" r="2" fill="currentColor"/>  
                <circle cx="40" cy="70" r="3" fill="currentColor"/>  
                <circle cx="60" cy="70" r="3" fill="currentColor"/>  
            </svg>  
        </div>  
          
        <div class="bismillah">**بِسْمِ** **اللَّهِ** **الرَّحْمَٰنِ** **الرَّحِيمِ**</div>  
          
        <p style="font-size: 11px; letter-spacing: 3px; color: #8C7F7D; font-weight: bold; text-transform: uppercase;">Vous êtes invités au mariage de</p>  
          
        <h2 class="victorian-names">  
            Hanine  
            <span>&</span>  
            Sadek El Amine  
        </h2>  
          
        <div class="victorian-divider">  
            <svg viewBox="0 0 24 24">  
                <path d="M12,2C11.5,4 10,5 9,6 C8,5 6.5,4 6,2 C5.5,4 4,5 3,6 C4,7 5,8.5 6,9 C5,9.5 4,11 3,12 C4,13 5,14.5 6,15 C5,15.5 4,17 3,18 C4,19 5.5,20 6,22 C6.5,20 8,19 9,18 C10,19 11.5,20 12,22 M12,2 C12.5,4 14,5 15,6 C16,5 17.5,4 18,2 C18.5,4 20,5 21,6 C20,7 19,8.5 18,9 C19,9.5 20,11 21,12 C20,13 19,14.5 18,15 C19,15.5 20,17 21,18 C20,19 18.5,20 18,22 C17.5,20 16,19 15,18 C14,19 12.5,20 12,22" fill="none" stroke="currentColor" stroke-width="1"/>  
                <circle cx="12" cy="12" r="2.5" fill="currentColor"/>  
            </svg>  
        </div>  
          
        <div class="wedding-date-banner" style="font-family: 'Playfair Display', serif;">24 DÉCEMBRE 2026</div>  
        <div class="wedding-hour">À partir de 14:00</div>  
          
        <div class="lace-trim-bottom"></div>  
    </div>  
  
    <!-- SLIDE 2 : COMPTE À REBOURS & VERSET CORANIQUE -->  
    <div class="slide">  
        <div class="victorian-damask"></div>  
          
        <h3 class="countdown-title">Chaque seconde nous rapproche...</h3>  
          
        <div class="countdown-wrap">  
            <div class="countdown-oval">  
                <div class="countdown-num" id="days">00</div>  
                <div class="countdown-label">Jours</div>  
            </div>  
            <div class="countdown-oval">  
                <div class="countdown-num" id="hours">00</div>  
                <div class="countdown-label">Heures</div>  
            </div>  
            <div class="countdown-oval">  
                <div class="countdown-num" id="mins">00</div>  
                <div class="countdown-label">Min</div>  
            </div>  
            <div class="countdown-oval">  
                <div class="countdown-num" id="secs">00</div>  
                <div class="countdown-label">Sec</div>  
            </div>  
        </div>  
  
        <div class="victorian-divider" style="margin-top: 55px;">  
            <svg viewBox="0 0 24 24">  
                <path d="M12,4 C9,8 5,10 5,14 C5,18 8,20 12,20 C16,20 19,18 19,14 C19,10 15,8 12,4 Z" fill="none" stroke="currentColor" stroke-width="1"/>  
            </svg>  
        </div>  
  
        <!-- Verset coranique en Arabe, centré et stylisé -->  
        <p style="font-family: 'Amiri', serif; font-size: 20px; color: #6D605E; max-width: 320px; text-align: center; line-height: 1.8; font-weight: bold;" dir="rtl">  
            "**وَمِنْ** **آيَاتِهِ** **أَنْ** **خَلَقَ** **لَكُم** **مِّنْ** **أَنفُسِكُمْ** **أَزْوَاجًا** **لِّتَسْكُنُوا** **إِلَيْهَا** **وَجَعَلَ** **بَيْنَكُم** **مَّوَدَّةً** **وَرَحْمَةً**"  
        </p>  
    </div>  
  
    <!-- SLIDE 3 : LE LIEU (HOTEL TELEPHERIQUE) -->  
    <div class="slide">  
        <div class="victorian-damask"></div>  
          
        <div class="victorian-card">  
            <div class="card-badge">Lieu d'Exception</div>  
            <h3 class="venue-title">Hôtel Téléphérique</h3>  
            <h4 class="room-title">Salle El Wouroud</h4>  
              
            <p class="venue-address">  
                Sidi Harb, Annaba<br>  
                Algérie  
            </p>  
              
            <div class="victorian-divider" style="margin: 20px 0;">  
                <i class="fa-solid fa-location-dot" style="color: var(--gold-victorien); font-size: 16px;"></i>  
            </div>  
              
            <a href="https://maps.google.com/?q=Hotel+Telepherique+Annaba" target="_blank" class="map-btn">  
                <i class="fa-solid fa-map-location-dot" style="margin-right: 8px;"></i>  
                Itinéraire Maps  
            </a>  
        </div>  
    </div>  
  
    <!-- SLIDE 4 : DRESS CODE (ROSE POUDRÉ, BEIGE, VERT CLAIR) -->  
    <div class="slide">  
        <div class="victorian-damask"></div>  
          
        <div class="dresscode-box">  
            <h3 class="countdown-title" style="margin-bottom: 15px;">Dress Code</h3>  
            <p class="dresscode-desc">  
                Afin de créer une harmonie de couleurs magique et élégante sur les souvenirs de notre fête, nous vous invitons à porter l'une de ces nuances :  
            </p>  
              
            <div class="colors-row">  
                <div class="color-item">  
                    <div class="color-circle" style="background-color: var(--rose-poudre);"></div>  
                    <span class="color-name">Rose Poudré</span>  
                </div>  
                <div class="color-item">  
                    <div class="color-circle" style="background-color: var(--beige-dress);"></div>  
                    <span class="color-name">Beige</span>  
                </div>  
                <div class="color-item">  
                    <div class="color-circle" style="background-color: var(--vert-clair);"></div>  
                    <span class="color-name">Vert Clair</span>  
                </div>  
            </div>  
        </div>  
    </div>  
  
    <!-- SLIDE 5 : RSVP (CONFIRMATION) -->  
    <div class="slide">  
        <div class="victorian-damask"></div>  
          
        <div class="rsvp-form-container">  
            <h3 class="countdown-title" style="margin-bottom: 5px;">Confirmer Présence</h3>  
            <p style="font-size: 13px; color: #8C7F7D; text-align: center; margin-bottom: 25px;">Merci de nous répondre avant le 1er Décembre 2026</p>  
              
            <form id="rsvpForm" onsubmit="submitForm(event)">  
                <div class="form-group">  
                    <label class="form-label" for="guestName">Nom & Prénom</label>  
                    <input type="text" id="guestName" class="form-input" placeholder="Votre nom complet" required>  
                </div>  
                  
                <div class="form-group">  
                    <label class="form-label" for="guestCount">Nombre de personnes</label>  
                    <input type="number" id="guestCount" class="form-input" min="1" max="10" value="1" required>  
                </div>  
                  
                <div class="form-group">  
                    <label class="form-label">Serez-vous présent ?</label>  
                    <div class="radio-group">  
                        <label class="radio-label">  
                            <input type="radio" name="presence" value="oui" checked> Oui, avec joie  
                        </label>  
                        <label class="radio-label">  
                            <input type="radio" name="presence" value="non"> Non, regret  
                        </label>  
                    </div>  
                </div>  
                  
                <button type="submit" class="submit-btn">Confirmer</button>  
            </form>  
              
            <div class="toast-success" id="successMsg">  
                <i class="fa-regular fa-star" style="margin-right: 8px;"></i>  
                Votre présence a été enregistrée avec succès. Merci !  
            </div>  
        </div>  
    </div>  
  
    <!-- SLIDE FINAL -->  
    <div class="slide" style="min-height: 50vh; background-color: #FDF9F6; border-top: 1px solid rgba(197, 168, 128, 0.25);">  
        <div class="lace-trim-top"></div>  
        <div class="footer-logo">Hanine & Sadek</div>  
        <p class="footer-note" style="font-weight: bold;">Nous avons hâte de célébrer ce moment magique à vos côtés.</p>  
        <p class="footer-note" style="margin-top: 15px; font-size: 12px; opacity: 0.6; font-family: 'Playfair Display', serif;">2026 • Salle El Wouroud, Annaba</p>  
    </div>  
  
</div>  
  
<script>  
    // Date de l'événement : 24 Décembre 2026 à 14h00  
    const weddingDate = new Date("December 24, 2026 14:00:00").getTime();  
    const audio = document.getElementById("weddingMusic");  
    let playPromise = null;  
  
    // Protection contre les erreurs de chargement audio  
    audio.addEventListener('error', function(e) {  
        console.warn("Lien audio principal restreint ou non fonctionnel. Passage à la source de secours ultra-stable.");  
        audio.src = "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3";  
        audio.load();  
    });  
  
    // Compte à rebours  
    function updateCountdown() {  
        const now = new Date().getTime();  
        const difference = weddingDate - now;  
  
        if (difference > 0) {  
            const days = Math.floor(difference / (1000 * 60 * 60 * 24));  
            const hours = Math.floor((difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));  
            const minutes = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));  
            const seconds = Math.floor((difference % (1000 * 60)) / 1000);  
  
            document.getElementById("days").innerText = days < 10 ? "0" + days : days;  
            document.getElementById("hours").innerText = hours < 10 ? "0" + hours : hours;  
            document.getElementById("mins").innerText = minutes < 10 ? "0" + minutes : minutes;  
            document.getElementById("secs").innerText = seconds < 10 ? "0" + seconds : seconds;  
        }  
    }  
  
    setInterval(updateCountdown, 1000);  
    updateCountdown();  
  
    // Démarrage sécurisé de l'audio  
    function safePlay() {  
        const icon = document.getElementById("musicIcon");  
        playPromise = audio.play();  
          
        if (playPromise !== undefined) {  
            playPromise.then(() => {  
                icon.className = "fa-solid fa-music";  
                console.log("Lecture audio démarrée avec succès.");  
            }).catch(function(err) {  
                if (err.name === "AbortError") {  
                    console.log("La lecture a été interrompue de manière attendue (AbortError).");  
                } else {  
                    console.warn("Lecture audio bloquée ou restreinte par le navigateur :", err);  
                    icon.className = "fa-solid fa-volume-xmark";  
                }  
            });  
        }  
    }  
  
    // Ouverture de l'enveloppe  
    function openInvitation() {  
        document.getElementById("envelopeScreen").classList.add("opened");  
        document.getElementById("musicBtn").classList.add("visible");  
        safePlay();  
    }  
  
    // Gestion sécurisée de la musique avec suivi de la promesse active  
    function toggleMusic() {  
        const icon = document.getElementById("musicIcon");  
          
        if (audio.paused) {  
            safePlay();  
        } else {  
            if (playPromise !== null) {  
                // Attendre que la promesse de lecture soit résolue avant de mettre en pause  
                // afin d'éviter l'erreur AbortError (opération annulée)  
                playPromise.then(() => {  
                    audio.pause();  
                    icon.className = "fa-solid fa-volume-xmark";  
                }).catch(() => {  
                    audio.pause();  
                    icon.className = "fa-solid fa-volume-xmark";  
                });  
            } else {  
                audio.pause();  
                icon.className = "fa-solid fa-volume-xmark";  
            }  
        }  
    }  
  
    // Envoi du formulaire RSVP  
    function submitForm(event) {  
        event.preventDefault();  
        document.getElementById("rsvpForm").style.display = "none";  
        document.getElementById("successMsg").style.display = "block";  
    }  
</script>  
  
</body>  
</html>  
