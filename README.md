<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI ELEC - Électricité Générale Haute Performance</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        /* --- DESIGN SYSTEM DE LUXE --- */
        :root {
            --bg-main: #161616;
            --bg-card: #222222;
            --bg-card-hover: #2a2a2a;
            --gold: #a38f7d;
            --gold-glow: rgba(163, 143, 125, 0.35);
            --gold-light: #d1c4b9;
            --text-main: #ffffff;
            --text-muted: #a5a5a5;
            --neon-red: #ff3333;
            --neon-red-glow: rgba(255, 51, 51, 0.4);
            --bezier-premium: cubic-bezier(0.76, 0, 0.24, 1);
            --transition-smooth: all 0.4s cubic-bezier(0.25, 1, 0.5, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            -webkit-font-smoothing: antialiased;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-main);
            overflow-x: hidden;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            background-image: 
                radial-gradient(circle at 80% 20%, rgba(163, 143, 125, 0.08) 0%, transparent 50%),
                radial-gradient(circle at 10% 80%, rgba(163, 143, 125, 0.05) 0%, transparent 50%);
            background-attachment: fixed;
        }

        /* --- ANIMATIONS --- */
        @keyframes pulseNeonGold {
            0% { box-shadow: 0 0 0 0 rgba(163, 143, 125, 0.4), 0 10px 20px rgba(0,0,0,0.4); }
            70% { box-shadow: 0 0 0 15px rgba(163, 143, 125, 0), 0 10px 20px rgba(0,0,0,0.4); }
            100% { box-shadow: 0 0 0 0 rgba(163, 143, 125, 0), 0 10px 20px rgba(0,0,0,0.4); }
        }

        @keyframes pulseNeonRed {
            0% { box-shadow: 0 0 0 0 rgba(255, 51, 51, 0.5), 0 10px 20px rgba(0,0,0,0.4); transform: scale(1); }
            50% { transform: scale(1.02); }
            100% { box-shadow: 0 0 0 20px rgba(255, 51, 51, 0), 0 10px 20px rgba(0,0,0,0.4); transform: scale(1); }
        }

        @keyframes electricLine {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        /* --- LOGIQUE DE ROUTING & TRANSITIONS --- */
        .page-container {
            position: relative;
            flex: 1;
            width: 100%;
        }

        .page {
            display: none;
            opacity: 0;
            transform: scale(0.96) translateY(30px);
            transition: opacity 0.6s var(--bezier-premium), transform 0.6s var(--bezier-premium);
            padding: 160px 8% 100px !important;
            width: 100%;
            position: absolute;
            top: 0;
            left: 0;
        }

        .page.active {
            display: block;
            opacity: 1;
            transform: scale(1) translateY(0);
            position: relative;
            z-index: 10;
        }

        .section-header {
            text-align: center;
            max-width: 800px;
            margin: 0 auto 80px;
        }

        .section-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 3rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: #fff;
            margin-bottom: 20px;
        }

        .section-title span {
            color: var(--gold);
            text-shadow: 0 0 20px var(--gold-glow);
        }

        .section-subtitle {
            color: var(--text-muted);
            font-size: 1.15rem;
        }

        /* --- BARRE DE NAVIGATION --- */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 30px 8%;
            background: rgba(18, 18, 18, 0.85);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.04);
        }

        .logo {
            font-family: 'Orbitron', sans-serif;
            font-size: 2rem;
            font-weight: 700;
            color: var(--gold);
            text-decoration: none;
            letter-spacing: 3px;
            cursor: pointer;
            text-shadow: 0 0 10px var(--gold-glow);
        }

        .logo span { color: #fff; font-weight: 400; }

        nav {
            display: flex;
            background: rgba(255, 255, 255, 0.03);
            padding: 8px 15px;
            border-radius: 40px;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        nav span {
            color: var(--text-muted);
            font-weight: 500;
            padding: 10px 24px;
            cursor: pointer;
            border-radius: 30px;
            transition: var(--transition-smooth);
            font-size: 0.95rem;
            letter-spacing: 0.5px;
        }

        nav span:hover { color: #fff; }

        nav span.active-nav {
            color: #161616;
            background-color: var(--gold);
            font-weight: 600;
            box-shadow: 0 5px 15px var(--gold-glow);
        }

        /* --- BOUTONS HAUTE INTERACTIVITÉ --- */
        .btn {
            padding: 18px 36px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.05rem;
            letter-spacing: 0.5px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            border: none;
            cursor: pointer;
            transition: var(--transition-smooth);
            position: relative;
            overflow: hidden;
        }

        .btn-gold {
            background: linear-gradient(135deg, var(--gold), #7c6b5e);
            color: #fff;
            box-shadow: 0 10px 20px rgba(0,0,0,0.3);
        }

        .btn-gold::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transform: translateX(-100%);
        }

        .btn-gold:hover::before { animation: electricLine 1.5s infinite; }

        .btn-gold:hover {
            transform: translateY(-6px) scale(1.02);
            box-shadow: 0 15px 30px var(--gold-glow);
            background: linear-gradient(135deg, var(--gold-light), var(--gold));
        }

        .btn-outline {
            background: rgba(255,255,255,0.02);
            color: #fff;
            border: 2px solid var(--gold);
        }

        .btn-outline:hover {
            background: var(--gold);
            color: #161616;
            transform: translateY(-4px);
            box-shadow: 0 10px 25px var(--gold-glow);
        }

        .btn-urgence {
            background: linear-gradient(135deg, #d32f2f, #9a1f1f);
            color: #fff;
            font-family: 'Orbitron', sans-serif;
            font-size: 1.2rem;
            padding: 22px 45px;
            letter-spacing: 1px;
            animation: pulseNeonRed 2.5s infinite;
        }

        .btn-urgence:hover {
            background: linear-gradient(135deg, #ff4444, #d32f2f);
            box-shadow: 0 15px 35px var(--neon-red-glow);
            transform: translateY(-5px);
        }

        .btn-link {
            background: none;
            color: var(--gold-light);
            padding: 12px 0;
            font-weight: 600;
            border-bottom: 2px solid rgba(163, 143, 125, 0.2);
            border-radius: 0;
            width: fit-content;
        }

        .btn-link:hover {
            color: #fff;
            border-color: var(--gold-light);
            padding-left: 10px;
        }

        .btn-pulse { animation: pulseNeonGold 2.2s infinite; }

        /* --- PAGE 1 : ACCUEIL --- */
        .hero-layout { display: flex; align-items: center; min-height: 65vh; }
        .hero-text { max-width: 900px; }
        .hero-text h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: 4.5rem;
            font-weight: 700;
            line-height: 1.1;
            margin-bottom: 30px;
            letter-spacing: 1px;
        }
        .hero-text h1 span { color: var(--gold); text-shadow: 0 0 30px var(--gold-glow); }
        .slogan-box {
            font-size: 1.8rem;
            color: var(--gold-light);
            font-style: italic;
            margin-bottom: 40px;
            border-left: 5px solid var(--gold);
            padding-left: 25px;
            font-weight: 300;
            line-height: 1.4;
        }
        .hero-text p { font-size: 1.25rem; color: var(--text-muted); margin-bottom: 60px; max-width: 750px; }
        .hero-cta-group { display: flex; gap: 30px; flex-wrap: wrap; }

        /* --- PAGE 2 : PRESTATIONS (GRILLE ENRICHIRE ET PLUS LOURDE) --- */
        .services-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
        }

        .card-luxe {
            background: var(--bg-card);
            border: 1px solid rgba(255,255,255,0.03);
            padding: 45px 35px;
            border-radius: 24px;
            transition: var(--transition-smooth);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            position: relative;
            overflow: hidden;
        }

        .card-luxe::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 4px;
            background: linear-gradient(90deg, transparent, var(--gold), transparent);
            transform: scaleX(0);
            transition: var(--transition-smooth);
        }

        .card-luxe:hover::before { transform: scaleX(1); }

        .card-luxe:hover {
            transform: translateY(-12px);
            background: var(--bg-card-hover);
            border-color: rgba(163, 143, 125, 0.3);
            box-shadow: 0 25px 50px rgba(0,0,0,0.5), 0 0 30px rgba(163, 143, 125, 0.1);
        }

        .card-icon {
            font-size: 3rem;
            color: var(--gold);
            margin-bottom: 25px;
            transition: var(--transition-smooth);
            display: inline-block;
        }

        .card-luxe:hover .card-icon {
            transform: scale(1.15) translateY(-3px);
            text-shadow: 0 0 20px var(--gold-glow);
        }

        .card-luxe h3 {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.45rem;
            margin-bottom: 15px;
            letter-spacing: 1px;
        }

        .card-luxe p {
            color: var(--text-muted);
            font-size: 1rem;
            line-height: 1.6;
            margin-bottom: 30px;
        }

        /* --- PAGE 3 : GRILLE TARIFAIRE --- */
        .tarifs-layout {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 35px;
            max-width: 1200px;
            margin: 0 auto;
        }
        .price-box {
            background: linear-gradient(180deg, var(--bg-card) 0%, #1c1c1c 100%);
            border: 1px solid rgba(255, 255, 255, 0.03);
            border-radius: 20px;
            padding: 40px;
            text-align: center;
            transition: var(--transition-smooth);
        }
        .price-box:hover {
            border-color: var(--gold);
            transform: scale(1.04);
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
        }
        .price-box h4 { font-size: 1.2rem; color: var(--text-muted); text-transform: uppercase; margin-bottom: 20px; letter-spacing: 1px; }
        .price-value { font-family: 'Orbitron', sans-serif; font-size: 2.8rem; color: var(--gold-light); font-weight: 700; margin-bottom: 10px; }
        .price-value span { font-size: 1.2rem; color: var(--text-muted); font-family: 'Poppins'; }
        .price-detail { font-size: 0.95rem; color: var(--text-muted); border-top: 1px solid rgba(255,255,255,0.05); padding-top: 20px; margin-top: 20px; }

        /* --- PAGE 4 : CONTACT --- */
        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 70px;
            max-width: 1300px;
            margin: 0 auto;
        }
        .contact-details h3 { font-family: 'Orbitron', sans-serif; font-size: 2.2rem; margin-bottom: 30px; letter-spacing: 1px; }
        .luxe-info-row {
            display: flex;
            align-items: center;
            gap: 30px;
            margin-bottom: 40px;
            background: rgba(255,255,255,0.01);
            padding: 20px;
            border-radius: 16px;
            border: 1px solid rgba(255,255,255,0.02);
            transition: var(--transition-smooth);
        }
        .luxe-info-row:hover { background: rgba(163, 143, 125, 0.04); border-color: rgba(163, 143, 125, 0.1); transform: translateX(10px); }
        .luxe-info-row i {
            font-size: 1.6rem;
            color: var(--gold);
            width: 60px;
            height: 60px;
            background: rgba(163, 143, 125, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
        }
        .luxe-info-text p:first-child { font-size: 0.9rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1px; }
        .luxe-info-text p:last-child, .luxe-info-text a { font-size: 1.3rem; color: #fff; font-weight: 500; text-decoration: none; }
        .block-urgence {
            background: radial-gradient(circle at top, rgba(211, 47, 47, 0.15) 0%, var(--bg-card) 100%);
            border: 1px solid rgba(211, 47, 47, 0.2);
            border-radius: 30px;
            padding: 60px;
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 35px;
            box-shadow: 0 30px 60px rgba(0,0,0,0.4);
        }
        .block-urgence h4 { font-family: 'Orbitron', sans-serif; font-size: 1.8rem; letter-spacing: 1px; }

        /* --- FOOTER --- */
        footer { background-color: #0d0d0d; padding: 50px 8%; text-align: center; border-top: 1px solid rgba(255,255,255,0.02); color: var(--text-muted); font-size: 0.95rem; letter-spacing: 0.5px; margin-top: auto; }

        @media (max-width: 1024px) {
            header { padding: 25px 5%; }
            nav { display: none; }
            .hero-text h1 { font-size: 3rem; }
            .slogan-box { font-size: 1.4rem; }
            .page { padding: 140px 5% 80px !important; }
            .contact-grid { gap: 40px; }
        }
    </style>
</head>
<body>

    <header>
        <div onclick="changePage('accueil')" class="logo">AI <span>ELEC</span></div>
        <nav>
            <span id="nav-accueil" class="active-nav" onclick="changePage('accueil')">Accueil</span>
            <span id="nav-services" onclick="changePage('services')">Prestations</span>
            <span id="nav-tarifs" onclick="changePage('tarifs')">Tarifs & Devis</span>
            <span id="nav-contact" onclick="changePage('contact')">Contact</span>
        </nav>
        <a href="tel:0759527895" class="btn btn-gold"><i class="fa-solid fa-phone-volume"></i> 07 59 52 78 95</a>
    </header>

    <div class="page-container">

        <div id="page-accueil" class="page active">
            <div class="hero-layout">
                <div class="hero-text">
                    <h1>AI ELEC<br><span>Électricité Générale</span></h1>
                    <div class="slogan-box">« Ne restez pas dans le noir, on a la lumière à tous les étages »</div>
                    <p>Idriss Aissaoui met son expertise rigoureuse de l'électricité au service des particuliers et des professionnels de Saint-Martin-d'Hères et de la métropole grenobloise. Exigence, sécurité aux normes NF C 15-100 et réactivité totale.</p>
                    <div class="hero-cta-group">
                        <button onclick="changePage('contact')" class="btn btn-gold btn-pulse">Initier un projet de Devis <i class="fa-solid fa-file-waveform"></i></button>
                        <button onclick="changePage('services')" class="btn btn-outline">Explorer nos expertises</button>
                    </div>
                </div>
            </div>
        </div>

        <div id="page-services" class="page">
            <div class="section-header">
                <h2 class="section-title">Nos <span>Expertises</span></h2>
                <p class="section-subtitle">Découvrez notre gamme complète d'interventions de haute précision pour sécuriser, moderniser et valoriser vos infrastructures électriques.</p>
            </div>
            <div class="services-container">
                
                <div class="card-luxe">
                    <div>
                        <div class="card-icon"><i class="fa-solid fa-shield-halved"></i></div>
                        <h3>Rénovation & Conformité</h3>
                        <p>Remise à niveau complète de vos installations vétustes selon la norme NF C 15-100. Diagnostic approfondi, remplacement de tableaux électriques obsolètes, pose de disjoncteurs différentiels haute sensibilité et distribution encastrée ou sous goulotte sécurisée.</p>
                    </div>
                    <button onclick="changePage('contact')" class="btn btn-link">Démarrer une étude de rénovation <i class="fa-solid fa-arrow-right-long"></i></button>
                </div>
                
                <div class="card-luxe">
                    <div>
                        <div class="card-icon"><i class="fa-solid fa-bolt-lightning"></i></div>
                        <h3>Dépannage Critique 24h/7j</h3>
                        <p>Coupure de courant totale, court-circuit localisé, tableau qui disjoncte en boucle ou panne d'équipements prioritaires. Recherche de panne méthodique par mesures diélectriques, isolation du défaut et remise en service immédiate pour votre sécurité.</p>
                    </div>
                    <a href="tel:0759527895" class="btn btn-link" style="color: #ff5252; border-color: rgba(255,82,82,0.3);">Déclencher une urgence <i class="fa-solid fa-phone"></i></a>
                </div>
                
                <div class="card-luxe">
                    <div>
                        <div class="card-icon"><i class="fa-solid fa-car-battery"></i></div>
                        <h3>Bornes IRVE (Véhicules Électriques)</h3>
                        <p>Installation sécurisée de stations de recharge et bornes murales (Wallbox) à domicile ou en entreprise. Analyse de la puissance disponible sur votre compteur, pose de protections dédiées et paramétrage pour une recharge rapide et optimisée sans coupure.</p>
                    </div>
                    <button onclick="changePage('contact')" class="btn btn-link">Chiffrer une installation de borne <i class="fa-solid fa-arrow-right-long"></i></button>
                </div>

                <div class="card-luxe">
                    <div>
                        <div class="card-icon"><i class="fa-solid fa-lightbulb"></i></div>
                        <h3>Éclairage Architectural & LED</h3>
                        <p>Modernisation complète de vos systèmes lumineux intérieurs et extérieurs. Relamping LED basse consommation pour réduire vos factures, intégration de rubans LED esthétiques, spots encastrés, variateurs d'ambiance et projecteurs étanches extérieurs avec détecteurs.</p>
                    </div>
                    <button onclick="changePage('contact')" class="btn btn-link">Optimiser mes éclairages <i class="fa-solid fa-arrow-right-long"></i></button>
                </div>

                <div class="card-luxe">
                    <div>
                        <div class="card-icon"><i class="fa-solid fa-temperature-arrow-up"></i></div>
                        <h3>Génie Thermique & Chauffage</h3>
                        <p>Remplacement de vos anciens convecteurs énergivores par des radiateurs à inertie sèche ou fluide de dernière génération. Configuration de thermostats d'ambiance programmables pour réguler votre confort pièce par pièce et économiser l'énergie.</p>
                    </div>
                    <button onclick="changePage('contact')" class="btn btn-link">Consulter pour vos économies <i class="fa-solid fa-arrow-right-long"></i></button>
                </div>

                <div class="card-luxe">
                    <div>
                        <div class="card-icon"><i class="fa-solid fa-video"></i></div>
                        <h3>Sécurité, Alarmes & Domotique</h3>
                        <p>Protection de vos locaux par la pose d'alarmes anti-intrusion, de détecteurs de mouvements et de systèmes de vidéosurveillance connectés (caméras IP HD). Centralisation domotique pour piloter vos éclairages, volets et chauffages depuis votre smartphone.</p>
                    </div>
                    <button onclick="changePage('contact')" class="btn btn-link">Sécuriser mon logement <i class="fa-solid fa-arrow-right-long"></i></button>
                </div>
            </div>
        </div>

        <div id="page-tarifs" class="page">
            <div class="section-header">
                <h2 class="section-title">Barème <span>Transparent</span></h2>
                <p class="section-subtitle">Chaque intervention fait l'objet d'une analyse complète. Voici nos bases tarifaires indicatives hors taxes.</p>
            </div>
            <div class="tarifs-layout">
                <div class="price-box">
                    <h4>Main d'Œuvre</h4>
                    <div class="price-value">45 € <span>/ heure</span></div>
                    <p class="price-detail">Technicien qualifié sur site</p>
                </div>
                <div class="price-box">
                    <h4>Déplacement</h4>
                    <div class="price-value">35 € <span>/ fixe</span></div>
                    <p class="price-detail">Zone Grenoble & Agglomération</p>
                </div>
                <div class="price-box">
                    <h4>Forfait Urgence</h4>
                    <div class="price-value">80 € <span>/ forfait</span></div>
                    <p class="price-detail">Inclus : déplacement + 1ère heure de diagnostic</p>
                </div>
                <div class="price-box">
                    <h4>Tableau Élec</h4>
                    <div class="price-value">750 € <span>/ base</span></div>
                    <p class="price-detail">Remplacement complet matériel Pro inclus</p>
                </div>
            </div>
            <div style="text-align: center; margin-top: 70px;">
                <button onclick="changePage('contact')" class="btn btn-gold"><i class="fa-solid fa-calculator"></i> Demander une estimation gratuite sur-mesure</button>
            </div>
        </div>

        <div id="page-contact" class="page">
            <div class="contact-grid">
                <div class="contact-details">
                    <h3>Canaux Professionnels</h3>
                    <div class="luxe-info-row">
                        <i class="fa-solid fa-user-tie"></i>
                        <div class="luxe-info-text">
                            <p>Directeur Technique</p>
                            <p>Aissaoui Idriss</p>
                        </div>
                    </div>
                    <div class="luxe-info-row">
                        <i class="fa-solid fa-phone-flip"></i>
                        <div class="luxe-info-text">
                            <p>Ligne Directe</p>
                            <a href="tel:0759527895">07.59.52.78.95</a>
                        </div>
                    </div>
                    <div class="luxe-info-row">
                        <i class="fa-solid fa-envelope-open-text"></i>
                        <div class="luxe-info-text">
                            <p>Courrier Électronique</p>
                            <a href="mailto:idriss.drshd@gmail.com">idriss.drshd@gmail.com</a>
                        </div>
                    </div>
                    <div class="luxe-info-row">
                        <i class="fa-solid fa-map-location-dot"></i>
                        <div class="luxe-info-text">
                            <p>Siège Social</p>
                            <p>20 rue Auguste Blanqui, 38400 St Martin d'Hères</p>
                        </div>
                    </div>
                </div>
                
                <div class="block-urgence">
                    <i class="fa-solid fa-triangle-exclamation" style="font-size: 4.5rem; color: #ff3333; text-shadow: 0 0 20px var(--neon-red-glow);"></i>
                    <div>
                        <h4>Cellule de Crise Électrique</h4>
                        <p style="color: var(--text-muted); margin-top: 10px; font-size: 1.05rem;">Une panne totale met en péril votre sécurité. Service d'astreinte immédiat.</p>
                    </div>
                    <a href="tel:0759527895" class="btn btn-urgence"><i class="fa-solid fa-headset"></i> CLIQUEZ POUR APPELER EN URGENCE (24h/7j)</a>
                </div>
            </div>
        </div>

    </div>

    <footer>
        <p>© 2026 AI ELEC - Électricité Générale & Rénovation Technologique. Tous droits réservés.</p>
    </footer>

    <script>
        function changePage(pageId) {
            const activePage = document.querySelector('.page.active');
            const targetPage = document.getElementById('page-' + pageId);
            
            if (activePage && targetPage && activePage !== targetPage) {
                activePage.style.opacity = '0';
                activePage.style.transform = 'scale(0.96) translateY(-20px)';
                
                setTimeout(() => {
                    activePage.classList.remove('active');
                    
                    targetPage.style.opacity = '0';
                    targetPage.style.transform = 'scale(0.96) translateY(30px)';
                    targetPage.classList.add('active');
                    
                    targetPage.offsetHeight; 
                    
                    targetPage.style.opacity = '1';
                    targetPage.style.transform = 'scale(1) translateY(0)';
                    
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                }, 400);

                document.querySelectorAll('nav span').forEach(navItem => {
                    navItem.classList.remove('active-nav');
                });
                const currentNav = document.getElementById('nav-' + pageId);
                if (currentNav) currentNav.classList.add('active-nav');
            }
        }
    </script>
</body>
</html>
