# Copia-do-google
 🌟🌟html🌟🌟
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Google</title>
    <link rel="stylesheet" href="style.css">
    <link rel="icon" type="image/x-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🔍</text></svg>">
</head>
<body>
    <nav class="navbar">
        <div class="nav-left">
            <a href="#" id="aboutLink">Sobre</a>
            <a href="#" id="storeLink">Loja</a>
        </div>
        <div class="nav-right">
            <a href="#" id="gmailLink">Gmail</a>
            <a href="#" id="imagesLink">Imagens</a>
            <button class="menu-btn" id="menuBtn">☰</button>
            <button class="login-btn" id="loginBtn">Fazer login</button>
        </div>
    </nav>

    <main class="main-content">
        <!-- Página inicial -->
        <div class="home-page" id="homePage">
            <div class="logo">
                <span class="logo-blue">G</span>
                <span class="logo-red">o</span>
                <span class="logo-yellow">o</span>
                <span class="logo-blue">g</span>
                <span class="logo-green">l</span>
                <span class="logo-red">e</span>
            </div>

            <div class="search-container">
                <div class="search-box">
                    <span class="search-icon">🔍</span>
                    <input type="text" class="search-input" id="searchInput" placeholder="Pesquisar no Google ou digitar um URL">
                    <span class="mic-icon" title="Pesquisa por voz">🎤</span>
                    <span class="camera-icon" title="Pesquisa por imagem">📷</span>
                </div>
                
                <div class="search-buttons">
                    <button class="search-btn" id="searchBtn">Pesquisa Google</button>
                    <button class="lucky-btn" id="luckyBtn">Estou com sorte</button>
                </div>
            </div>

            <div class="language-offer">
                Oferecido pelo Google em: <a href="#">English</a>
            </div>
        </div>

        <!-- Página de resultados -->
        <div class="results-page" id="resultsPage" style="display: none;">
            <div class="results-header">
                <div class="results-logo" onclick="showHomePage()" style="cursor: pointer;">
                    <span class="logo-blue">G</span>
                    <span class="logo-red">o</span>
                    <span class="logo-yellow">o</span>
                    <span class="logo-blue">g</span>
                    <span class="logo-green">l</span>
                    <span class="logo-red">e</span>
                </div>
                
                <div class="results-search-box">
                    <div class="search-box results-search">
                        <span class="search-icon">🔍</span>
                        <input type="text" class="search-input" id="resultsSearchInput">
                        <span class="mic-icon">🎤</span>
                        <span class="camera-icon">📷</span>
                    </div>
                </div>
            </div>

            <div class="results-tabs">
                <a href="#" class="tab active" data-type="all">🔍 Todas</a>
                <a href="#" class="tab" data-type="web">🌐 Web</a>
                <a href="#" class="tab" data-type="images">🖼️ Imagens</a>
                <a href="#" class="tab" data-type="news">📰 Notícias</a>
                <a href="#" class="tab" data-type="videos">📺 Vídeos</a>
            </div>

            <div class="results-stats" id="resultsStats"></div>

            <div class="search-results" id="searchResults">
                <!-- Os resultados serão inseridos aqui via JavaScript -->
            </div>

            <div class="loading-spinner" id="loadingSpinner" style="display: none;">
                <div class="spinner"></div>
                <p>Pesquisando no DuckDuckGo...</p>
            </div>

            <div class="pagination" id="pagination">
                <!-- Paginação será inserida aqui -->
            </div>
        </div>
    </main>

    <footer class="footer" id="footer">
        <div class="footer-top">
            <span id="location">Brasil</span>
        </div>
        <div class="footer-bottom">
            <div class="footer-left">
                <a href="#">Sobre</a>
                <a href="#">Publicidade</a>
                <a href="#">Negócios</a>
                <a href="#">Como funciona a Pesquisa</a>
            </div>
            <div class="footer-right">
                <a href="#">Privacidade</a>
                <a href="#">Termos</a>
                <a href="#">Configurações</a>
            </div>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>



🌟🌟STYLE.CSS🌟🌟

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary-blue: #4285f4;
    --primary-red: #ea4335;
    --primary-yellow: #fbbc05;
    --primary-green: #34a853;
    --text-primary: #202124;
    --text-secondary: #5f6368;
    --text-tertiary: #70757a;
    --bg-primary: #ffffff;
    --bg-secondary: #f8f9fa;
    --bg-hover: #f1f3f4;
    --border-light: #dadce0;
    --border-hover: #d2e3fc;
    --shadow-light: 0 1px 6px rgba(32, 33, 36, 0.08);
    --shadow-medium: 0 2px 10px rgba(32, 33, 36, 0.12);
    --shadow-heavy: 0 4px 20px rgba(32, 33, 36, 0.15);
    --gradient-primary: linear-gradient(135deg, #4285f4, #34a853);
    --gradient-secondary: linear-gradient(135deg, #ea4335, #fbbc05);
    --radius-small: 8px;
    --radius-medium: 12px;
    --radius-large: 24px;
    --transition-fast: 0.2s ease;
    --transition-smooth: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    font-size: 14px;
    color: var(--text-primary);
    background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    line-height: 1.6;
}

/* Navbar Modernizada */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 24px;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--border-light);
    position: sticky;
    top: 0;
    z-index: 100;
}

.nav-left, .nav-right {
    display: flex;
    align-items: center;
    gap: 24px;
}

.navbar a {
    text-decoration: none;
    color: var(--text-secondary);
    font-size: 13px;
    font-weight: 500;
    padding: 8px 12px;
    border-radius: var(--radius-small);
    transition: all var(--transition-fast);
    position: relative;
}

.navbar a:hover {
    color: var(--primary-blue);
    background: var(--bg-hover);
    transform: translateY(-1px);
}

.navbar a::after {
    content: '';
    position: absolute;
    bottom: -2px;
    left: 50%;
    width: 0;
    height: 2px;
    background: var(--primary-blue);
    transition: all var(--transition-smooth);
    transform: translateX(-50%);
}

.navbar a:hover::after {
    width: 80%;
}

.menu-btn {
    background: none;
    border: none;
    cursor: pointer;
    padding: 10px;
    border-radius: 50%;
    transition: all var(--transition-fast);
    font-size: 18px;
    color: var(--text-secondary);
}

.menu-btn:hover {
    background: var(--bg-hover);
    color: var(--primary-blue);
    transform: scale(1.1);
}

.login-btn {
    background: var(--primary-blue);
    color: white;
    border: none;
    border-radius: 20px;
    padding: 10px 24px;
    cursor: pointer;
    font-weight: 500;
    font-size: 13px;
    transition: all var(--transition-smooth);
    box-shadow: 0 2px 8px rgba(66, 133, 244, 0.3);
}

.login-btn:hover {
    background: #3367d6;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(66, 133, 244, 0.4);
}

/* Main Content - Design Premium */
.main-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 40px 20px;
    margin-top: -80px;
}

/* Logo Centralizado e Animado */
.logo {
    font-size: 92px;
    font-weight: 700;
    margin-bottom: 40px;
    letter-spacing: -4px;
    background: linear-gradient(135deg, var(--primary-blue), var(--primary-green));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    position: relative;
    animation: logoFloat 3s ease-in-out infinite;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    text-align: center;
}

.logo span {
    display: inline-block;
    transition: transform 0.3s ease;
}

.logo:hover span {
    transform: scale(1.1);
}

.logo:hover span:nth-child(1) { transform: translateY(-5px) rotate(-5deg); }
.logo:hover span:nth-child(2) { transform: translateY(5px) rotate(5deg); }
.logo:hover span:nth-child(3) { transform: translateY(-3px) rotate(-3deg); }
.logo:hover span:nth-child(4) { transform: translateY(3px) rotate(3deg); }
.logo:hover span:nth-child(5) { transform: translateY(-4px) rotate(-4deg); }
.logo:hover span:nth-child(6) { transform: translateY(4px) rotate(4deg); }

@keyframes logoFloat {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-5px); }
}

.logo::after {
    content: '';
    position: absolute;
    bottom: -10px;
    left: 50%;
    transform: translateX(-50%);
    width: 100px;
    height: 3px;
    background: var(--gradient-primary);
    border-radius: 2px;
}

/* Search Container Moderno */
.search-container {
    width: 100%;
    max-width: 620px;
    position: relative;
}

.search-box {
    position: relative;
    display: flex;
    align-items: center;
    background: var(--bg-primary);
    border: 2px solid var(--border-light);
    border-radius: var(--radius-large);
    padding: 16px 20px;
    margin-bottom: 32px;
    transition: all var(--transition-smooth);
    box-shadow: var(--shadow-light);
}

.search-box:hover {
    border-color: var(--primary-blue);
    box-shadow: var(--shadow-medium);
    transform: translateY(-2px);
}

.search-box:focus-within {
    border-color: var(--primary-blue);
    box-shadow: 0 0 0 3px rgba(66, 133, 244, 0.1), var(--shadow-heavy);
    transform: translateY(-2px);
}

/* Ícones da barra de pesquisa - Mais para dentro */
.search-icon {
    margin-right: 16px;
    color: var(--text-tertiary);
    font-size: 18px;
    transition: color var(--transition-fast);
    display: flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    background: rgba(0, 0, 0, 0.05);
    border-radius: 50%;
    padding: 4px;
}

.search-box:focus-within .search-icon {
    color: var(--primary-blue);
    background: rgba(66, 133, 244, 0.1);
}

.mic-icon, .camera-icon {
    margin-left: 12px;
    color: var(--text-tertiary);
    cursor: pointer;
    font-size: 18px;
    padding: 10px;
    border-radius: 50%;
    transition: all var(--transition-fast);
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    background: rgba(0, 0, 0, 0.03);
    border: 1px solid transparent;
}

.mic-icon:hover, .camera-icon:hover {
    color: var(--primary-blue);
    background: rgba(66, 133, 244, 0.1);
    border-color: rgba(66, 133, 244, 0.2);
    transform: scale(1.1);
}

.mic-icon:active, .camera-icon:active {
    transform: scale(0.95);
}

/* Input centralizado */
.search-input {
    flex: 1;
    border: none;
    outline: none;
    font-size: 16px;
    background: transparent;
    color: var(--text-primary);
    font-weight: 400;
    padding: 4px 8px;
    margin: 0 8px;
}

.search-input::placeholder {
    color: var(--text-tertiary);
    font-weight: 400;
}

/* Search Buttons Estilizados */
.search-buttons {
    display: flex;
    justify-content: center;
    gap: 16px;
    margin-bottom: 32px;
}

.search-btn, .lucky-btn {
    background: var(--bg-secondary);
    border: 2px solid transparent;
    border-radius: 24px;
    color: var(--text-primary);
    font-size: 14px;
    font-weight: 500;
    padding: 12px 28px;
    cursor: pointer;
    transition: all var(--transition-smooth);
    position: relative;
    overflow: hidden;
}

.search-btn::before, .lucky-btn::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
    transition: left 0.5s;
}

.search-btn:hover::before, .lucky-btn:hover::before {
    left: 100%;
}

.search-btn:hover, .lucky-btn:hover {
    background: var(--bg-primary);
    border-color: var(--border-light);
    box-shadow: var(--shadow-medium);
    transform: translateY(-2px);
}

.search-btn:active, .lucky-btn:active {
    transform: translateY(0);
}

/* Language Offer */
.language-offer {
    margin-top: 24px;
    font-size: 13px;
    color: var(--text-secondary);
    text-align: center;
}

.language-offer a {
    text-decoration: none;
    color: var(--primary-blue);
    font-weight: 500;
    padding: 4px 8px;
    border-radius: var(--radius-small);
    transition: all var(--transition-fast);
}

.language-offer a:hover {
    background: var(--bg-hover);
    text-decoration: underline;
}

/* Página de Resultados - Design Premium */
.results-page {
    width: 100%;
    max-width: 1400px;
    margin: 0 auto;
    padding: 20px 40px;
    animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.results-header {
    display: flex;
    align-items: center;
    gap: 32px;
    margin-bottom: 24px;
    padding-bottom: 20px;
    border-bottom: 1px solid var(--border-light);
}

/* Logo menor na página de resultados */
.results-logo {
    font-size: 32px;
    font-weight: 700;
    letter-spacing: -1.5px;
    background: linear-gradient(135deg, var(--primary-blue), var(--primary-green));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    cursor: pointer;
    transition: all var(--transition-fast);
    padding: 8px 16px;
    border-radius: var(--radius-medium);
    display: flex;
    align-items: center;
}

.results-logo:hover {
    transform: scale(1.05);
    background: var(--gradient-primary);
    -webkit-background-clip: initial;
    -webkit-text-fill-color: initial;
    color: white;
    box-shadow: var(--shadow-medium);
}

.results-search-box {
    flex: 1;
    max-width: 680px;
}

.results-search .search-box {
    margin-bottom: 0;
    border-radius: var(--radius-large);
    background: rgba(255, 255, 255, 0.8);
    backdrop-filter: blur(10px);
}

/* Tabs de Resultados Estilizadas */
.results-tabs {
    display: flex;
    gap: 8px;
    padding: 16px 0;
    border-bottom: 1px solid var(--border-light);
    margin-bottom: 24px;
    overflow-x: auto;
}

.tab {
    text-decoration: none;
    color: var(--text-secondary);
    font-size: 14px;
    font-weight: 500;
    padding: 12px 20px;
    border-radius: 20px;
    transition: all var(--transition-smooth);
    white-space: nowrap;
    position: relative;
    overflow: hidden;
}

.tab::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(66, 133, 244, 0.1), transparent);
    transition: left 0.5s;
}

.tab:hover::before {
    left: 100%;
}

.tab:hover {
    color: var(--primary-blue);
    background: var(--bg-hover);
    transform: translateY(-1px);
}

.tab.active {
    color: var(--primary-blue);
    background: rgba(66, 133, 244, 0.1);
    border: 1px solid rgba(66, 133, 244, 0.2);
}

/* Estatísticas */
.results-stats {
    color: var(--text-tertiary);
    font-size: 14px;
    margin-bottom: 24px;
    padding: 12px 0;
    border-bottom: 1px solid var(--border-light);
}

/* Resultados da Pesquisa - Design Moderno */
.search-results {
    max-width: 700px;
    margin: 0 auto;
}

.result-item {
    margin-bottom: 32px;
    padding: 24px;
    border-radius: var(--radius-medium);
    background: var(--bg-primary);
    border: 1px solid transparent;
    transition: all var(--transition-smooth);
    position: relative;
    overflow: hidden;
}

.result-item::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 4px;
    height: 100%;
    background: var(--gradient-primary);
    opacity: 0;
    transition: opacity var(--transition-smooth);
}

.result-item:hover {
    border-color: var(--border-hover);
    box-shadow: var(--shadow-medium);
    transform: translateY(-2px);
}

.result-item:hover::before {
    opacity: 1;
}

.result-url {
    color: var(--text-primary);
    font-size: 14px;
    margin-bottom: 8px;
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 500;
}

.result-icon {
    width: 16px;
    height: 16px;
    border-radius: 2px;
}

.result-title {
    color: var(--primary-blue);
    text-decoration: none;
    font-size: 20px;
    font-weight: 400;
    margin-bottom: 12px;
    display: block;
    line-height: 1.4;
    transition: color var(--transition-fast);
}

.result-title:hover {
    color: #3367d6;
    text-decoration: underline;
}

.result-snippet {
    color: var(--text-secondary);
    font-size: 14px;
    line-height: 1.6;
}

.result-image {
    max-width: 200px;
    margin-top: 12px;
    border-radius: var(--radius-small);
    box-shadow: var(--shadow-light);
}

/* Resultados em Destaque */
.featured-result {
    background: linear-gradient(135deg, #f8fbff, #ffffff);
    border: 1px solid var(--border-hover);
    box-shadow: var(--shadow-light);
}

.featured-result::before {
    opacity: 1;
    background: var(--gradient-secondary);
}

/* Loading Spinner Animado */
.loading-spinner {
    text-align: center;
    padding: 60px 20px;
}

.spinner {
    border: 3px solid #f3f3f3;
    border-top: 3px solid var(--primary-blue);
    border-right: 3px solid var(--primary-red);
    border-bottom: 3px solid var(--primary-yellow);
    border-left: 3px solid var(--primary-green);
    border-radius: 50%;
    width: 50px;
    height: 50px;
    animation: spin 1.2s linear infinite;
    margin: 0 auto 20px;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

.loading-spinner p {
    color: var(--text-secondary);
    font-size: 16px;
    font-weight: 500;
}

/* Paginação Estilizada */
.pagination {
    display: flex;
    justify-content: center;
    gap: 8px;
    margin: 48px 0;
    padding-top: 32px;
    border-top: 1px solid var(--border-light);
}

.page-btn {
    background: var(--bg-secondary);
    border: 1px solid transparent;
    border-radius: 20px;
    color: var(--text-primary);
    padding: 10px 18px;
    cursor: pointer;
    font-size: 14px;
    font-weight: 500;
    transition: all var(--transition-smooth);
    min-width: 44px;
}

.page-btn:hover {
    background: var(--bg-primary);
    border-color: var(--border-light);
    box-shadow: var(--shadow-light);
    transform: translateY(-1px);
}

.page-btn.active {
    background: var(--primary-blue);
    color: white;
    border-color: var(--primary-blue);
    box-shadow: 0 2px 8px rgba(66, 133, 244, 0.3);
}

.page-dots {
    padding: 10px 8px;
    color: var(--text-tertiary);
    font-weight: 500;
}

/* Footer Moderno */
.footer {
    background: linear-gradient(135deg, var(--bg-secondary), #ffffff);
    border-top: 1px solid var(--border-light);
    margin-top: auto;
}

.footer-top {
    padding: 20px 40px;
    border-bottom: 1px solid var(--border-light);
    color: var(--text-tertiary);
    font-size: 15px;
    font-weight: 500;
}

.footer-bottom {
    display: flex;
    justify-content: space-between;
    padding: 20px 40px;
    flex-wrap: wrap;
    gap: 20px;
}

.footer-left, .footer-right {
    display: flex;
    gap: 24px;
}

.footer-bottom a {
    text-decoration: none;
    color: var(--text-tertiary);
    font-size: 14px;
    font-weight: 500;
    padding: 8px 12px;
    border-radius: var(--radius-small);
    transition: all var(--transition-fast);
}

.footer-bottom a:hover {
    color: var(--primary-blue);
    background: var(--bg-hover);
}

/* Estados de Erro e Vazio */
.error-message {
    background: linear-gradient(135deg, #ffeaea, #fff5f5);
    border: 1px solid #f28b82;
    color: #c5221f;
    padding: 24px;
    border-radius: var(--radius-medium);
    margin: 32px 0;
    text-align: center;
    box-shadow: var(--shadow-light);
}

.no-results {
    text-align: center;
    padding: 60px 20px;
    color: var(--text-secondary);
}

.no-results h3 {
    font-size: 24px;
    margin-bottom: 16px;
    color: var(--text-primary);
    font-weight: 400;
}

.no-results ul {
    text-align: left;
    display: inline-block;
    margin-top: 20px;
    list-style: none;
}

.no-results li {
    padding: 8px 0;
    position: relative;
    padding-left: 20px;
}

.no-results li::before {
    content: '•';
    color: var(--primary-blue);
    position: absolute;
    left: 0;
    font-weight: bold;
}

/* Responsive Design Aprimorado */
@media (max-width: 1200px) {
    .results-page {
        padding: 20px;
    }
}

@media (max-width: 768px) {
    .navbar {
        padding: 12px 16px;
    }
    
    .nav-left, .nav-right {
        gap: 16px;
    }
    
    .logo {
        font-size: 60px;
        margin-bottom: 32px;
    }
    
    .search-container {
        max-width: 90%;
    }
    
    .search-box {
        padding: 14px 16px;
    }
    
    .mic-icon, .camera-icon {
        padding: 8px;
        width: 36px;
        height: 36px;
        margin-left: 8px;
    }
    
    .search-buttons {
        flex-direction: column;
        align-items: center;
        gap: 12px;
    }
    
    .search-btn, .lucky-btn {
        width: 200px;
    }
    
    .results-header {
        flex-direction: column;
        gap: 20px;
    }
    
    .results-tabs {
        gap: 4px;
    }
    
    .tab {
        padding: 10px 16px;
        font-size: 13px;
    }
    
    .footer-bottom {
        flex-direction: column;
        text-align: center;
    }
    
    .footer-left, .footer-right {
        justify-content: center;
        flex-wrap: wrap;
    }
}

@media (max-width: 480px) {
    .logo {
        font-size: 48px;
    }
    
    .results-logo {
        font-size: 24px;
    }
    
    .result-item {
        padding: 20px;
    }
    
    .result-title {
        font-size: 18px;
    }
    
    .footer-top, .footer-bottom {
        padding: 20px;
    }
    
    .search-box {
        padding: 12px 14px;
    }
    
    .mic-icon, .camera-icon {
        padding: 6px;
        width: 32px;
        height: 32px;
        font-size: 16px;
    }
}

/* Animações Adicionais */
@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateX(-20px);
    }
    to {
        opacity: 1;
        transform: translateX(0);
    }
}

.result-item {
    animation: slideIn 0.3s ease-out;
}

/* Scrollbar Personalizada */
::-webkit-scrollbar {
    width: 8px;
}

::-webkit-scrollbar-track {
    background: var(--bg-secondary);
}

::-webkit-scrollbar-thumb {
    background: var(--border-light);
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: var(--text-tertiary);
}

/* Efeitos de Foco Melhorados */
button:focus-visible,
input:focus-visible,
a:focus-visible {
    outline: 2px solid var(--primary-blue);
    outline-offset: 2px;
    border-radius: var(--radius-small);
}




🌟🌟javascript🌟🌟

// Configurações - DuckDuckGo API (100% GRATUITA)
const SEARCH_CONFIG = {
    provider: 'duckduckgo',
    resultsPerPage: 10,
    baseUrl: 'https://api.duckduckgo.com/'
};

// Elementos DOM
const homePage = document.getElementById('homePage');
const resultsPage = document.getElementById('resultsPage');
const searchInput = document.getElementById('searchInput');
const resultsSearchInput = document.getElementById('resultsSearchInput');
const searchBtn = document.getElementById('searchBtn');
const luckyBtn = document.getElementById('luckyBtn');
const searchResults = document.getElementById('searchResults');
const resultsStats = document.getElementById('resultsStats');
const loadingSpinner = document.getElementById('loadingSpinner');
const pagination = document.getElementById('pagination');

// Estado da aplicação
let currentQuery = '';
let currentPage = 1;
let allResults = [];
let currentFilter = 'all';

// Inicialização
document.addEventListener('DOMContentLoaded', function() {
    initializeApp();
});

function initializeApp() {
    // Event Listeners de pesquisa
    searchBtn.addEventListener('click', performSearch);
    luckyBtn.addEventListener('click', imFeelingLucky);
    searchInput.addEventListener('keypress', handleSearchKeypress);
    resultsSearchInput.addEventListener('keypress', handleResultsSearchKeypress);
    
    // Menu
    const menuBtn = document.getElementById('menuBtn');
    menuBtn.addEventListener('click', function() {
        alert('🔍 Interface Clone do Google\nUsando DuckDuckGo API - 100% Gratuita!\n\nDesenvolvido com HTML, CSS e JavaScript');
    });
    
    // Links do header
    document.getElementById('aboutLink').addEventListener('click', (e) => {
        e.preventDefault();
        alert('Sobre o Google Clone\nEsta é uma interface clone do Google usando a API pública do DuckDuckGo');
    });
    
    document.getElementById('imagesLink').addEventListener('click', (e) => {
        e.preventDefault();
        currentFilter = 'images';
        switchFilter('images');
    });
    
    // Tabs de filtro
    document.querySelectorAll('.tab').forEach(tab => {
        tab.addEventListener('click', (e) => {
            e.preventDefault();
            const filterType = e.target.getAttribute('data-type');
            switchFilter(filterType);
        });
    });
}

// Função principal de pesquisa
async function performSearch() {
    const query = searchInput.value.trim();
    if (!query) {
        searchInput.focus();
        return;
    }
    
    currentQuery = query;
    currentPage = 1;
    currentFilter = 'all';
    
    showResultsPage();
    await performDuckDuckGoSearch(query);
}

// Função "Estou com sorte"
async function imFeelingLucky() {
    const query = searchInput.value.trim();
    if (!query) {
        searchInput.focus();
        return;
    }
    
    currentQuery = query;
    
    showResultsPage();
    showLoading(true);
    
    try {
        // Para "Estou com sorte", vamos direto para o primeiro resultado
        const response = await fetch(`https://api.duckduckgo.com/?q=${encodeURIComponent(query)}&format=json&no_html=1&skip_disambig=1`);
        const data = await response.json();
        
        if (data.Redirect) {
            // Se houver redirecionamento direto (para sites conhecidos)
            window.location.href = data.Redirect;
        } else if (data.AbstractURL) {
            // Se hiver um artigo principal
            window.location.href = data.AbstractURL;
        } else if (data.RelatedTopics && data.RelatedTopics.length > 0) {
            // Primeiro resultado relacionado
            const firstResult = data.RelatedTopics[0];
            if (firstResult.FirstURL) {
                window.location.href = firstResult.FirstURL;
            } else {
                throw new Error('Nenhum resultado direto encontrado');
            }
        } else {
            throw new Error('Nenhum resultado encontrado');
        }
    } catch (error) {
        console.error('Erro no "Estou com sorte":', error);
        // Se falhar, faz uma pesquisa normal
        await performDuckDuckGoSearch(query);
    } finally {
        showLoading(false);
    }
}

// Pesquisa usando DuckDuckGo API
async function performDuckDuckGoSearch(query, filter = 'all') {
    showLoading(true);
    clearResults();
    
    try {
        const response = await fetch(`https://api.duckduckgo.com/?q=${encodeURIComponent(query)}&format=json&no_html=1&skip_disambig=1`);
        
        if (!response.ok) {
            throw new Error(`Erro HTTP: ${response.status}`);
        }
        
        const data = await response.json();
        
        // Processar resultados do DuckDuckGo
        allResults = processDuckDuckGoResults(data, query);
        
        if (allResults.length === 0) {
            displayNoResults();
        } else {
            displayResults(getCurrentPageResults());
            displaySearchInfo(allResults.length);
            displayPagination();
        }
        
    } catch (error) {
        console.error('Erro na pesquisa:', error);
        displayError('Erro ao conectar com o serviço de pesquisa. Tente novamente.');
    } finally {
        showLoading(false);
    }
}

// Processar resultados do DuckDuckGo
function processDuckDuckGoResults(data, query) {
    const results = [];
    
    // 1. Resultado principal (Abstract/Resumo)
    if (data.Abstract && data.AbstractURL) {
        results.push({
            type: 'abstract',
            title: data.Heading || query,
            link: data.AbstractURL,
            snippet: data.Abstract,
            displayLink: extractDomain(data.AbstractURL),
            image: data.Image || null,
            isFeatured: true
        });
    }
    
    // 2. Definição (Answer)
    if (data.Answer) {
        results.push({
            type: 'answer',
            title: `Definição: ${query}`,
            link: data.AbstractURL || `https://duckduckgo.com/?q=${encodeURIComponent(query)}`,
            snippet: data.Answer,
            displayLink: 'duckduckgo.com',
            isFeatured: true
        });
    }
    
    // 3. Resultados relacionados (RelatedTopics)
    if (data.RelatedTopics) {
        data.RelatedTopics.forEach((topic, index) => {
            if (topic.FirstURL && topic.Text) {
                // Limitar o número de resultados relacionados para não sobrecarregar
                if (index < 15) {
                    results.push({
                        type: 'web',
                        title: extractTitleFromText(topic.Text) || query,
                        link: topic.FirstURL,
                        snippet: topic.Text,
                        displayLink: extractDomain(topic.FirstURL),
                        icon: topic.Icon?.URL || null
                    });
                }
            }
        });
    }
    
    // 4. Se não houver resultados suficientes, adicionar resultado de fallback
    if (results.length === 0) {
        results.push({
            type: 'web',
            title: `Pesquisa por: ${query}`,
            link: `https://duckduckgo.com/?q=${encodeURIComponent(query)}`,
            snippet: `Clique aqui para ver os resultados completos da pesquisa "${query}" no DuckDuckGo`,
            displayLink: 'duckduckgo.com'
        });
    }
    
    return results;
}

// Funções auxiliares
function extractDomain(url) {
    if (!url) return 'duckduckgo.com';
    try {
        const domain = new URL(url).hostname.replace('www.', '');
        return domain;
    } catch {
        return 'duckduckgo.com';
    }
}

function extractTitleFromText(text) {
    // Tenta extrair um título do texto (antes de um hífen ou dois pontos)
    const match = text.split(' - ')[0] || text.split(': ')[0];
    return match.length > 80 ? match.substring(0, 80) + '...' : match;
}

// Mostrar resultados na página
function displayResults(results) {
    if (results.length === 0) {
        displayNoResults();
        return;
    }
    
    const resultsHTML = results.map((result, index) => {
        const isFeatured = result.isFeatured ? 'featured-result' : '';
        
        return `
            <div class="result-item ${isFeatured}" data-type="${result.type}">
                <div class="result-url">
                    ${result.icon ? `<img src="${result.icon}" class="result-icon" alt="">` : ''}
                    ${result.displayLink}
                </div>
                <a href="${result.link}" class="result-title" target="_blank" rel="noopener">
                    ${result.title}
                </a>
                <div class="result-snippet">${result.snippet}</div>
                ${result.image ? `<img src="${result.image}" class="result-image" alt="${result.title}">` : ''}
            </div>
        `;
    }).join('');
    
    searchResults.innerHTML = resultsHTML;
}

// Mostrar "nenhum resultado"
function displayNoResults() {
    searchResults.innerHTML = `
        <div class="no-results">
            <h3>Nenhum resultado encontrado para "${currentQuery}"</h3>
            <p>Sugestões:</p>
            <ul>
                <li>Verifique a ortografia das palavras</li>
                <li>Tente usar palavras mais genéricas</li>
                <li>Tente outros termos de pesquisa</li>
            </ul>
        </div>
    `;
}

// Mostrar informações da pesquisa
function displaySearchInfo(totalResults) {
    resultsStats.innerHTML = `Aproximadamente ${totalResults} resultados encontrados`;
}

// Paginação
function displayPagination() {
    if (allResults.length <= SEARCH_CONFIG.resultsPerPage) {
        pagination.innerHTML = '';
        return;
    }
    
    const totalPages = Math.ceil(allResults.length / SEARCH_CONFIG.resultsPerPage);
    
    let paginationHTML = '';
    
    // Botão anterior
    if (currentPage > 1) {
        paginationHTML += `<button class="page-btn" onclick="previousPage()">‹ Anterior</button>`;
    }
    
    // Páginas
    for (let i = 1; i <= totalPages; i++) {
        if (i <= 5 || i === totalPages || Math.abs(i - currentPage) <= 1) {
            const active = i === currentPage ? 'active' : '';
            paginationHTML += `<button class="page-btn ${active}" onclick="goToPage(${i})">${i}</button>`;
        } else if (i === 6 && totalPages > 7) {
            paginationHTML += `<span class="page-dots">...</span>`;
        }
    }
    
    // Botão próximo
    if (currentPage < totalPages) {
        paginationHTML += `<button class="page-btn" onclick="nextPage()">Próximo ›</button>`;
    }
    
    pagination.innerHTML = paginationHTML;
}

// Navegação entre páginas
function getCurrentPageResults() {
    const startIndex = (currentPage - 1) * SEARCH_CONFIG.resultsPerPage;
    const endIndex = startIndex + SEARCH_CONFIG.resultsPerPage;
    return allResults.slice(startIndex, endIndex);
}

function goToPage(page) {
    currentPage = page;
    displayResults(getCurrentPageResults());
    displayPagination();
    window.scrollTo({ top: 0, behavior: 'smooth' });
}

function nextPage() {
    if (currentPage < Math.ceil(allResults.length / SEARCH_CONFIG.resultsPerPage)) {
        goToPage(currentPage + 1);
    }
}

function previousPage() {
    if (currentPage > 1) {
        goToPage(currentPage - 1);
    }
}

// Filtros de pesquisa
function switchFilter(filterType) {
    currentFilter = filterType;
    
    // Atualizar tabs ativas
    document.querySelectorAll('.tab').forEach(tab => {
        tab.classList.remove('active');
        if (tab.getAttribute('data-type') === filterType) {
            tab.classList.add('active');
        }
    });
    
    // Recarregar resultados com filtro
    if (allResults.length > 0) {
        const filteredResults = filterResultsByType(allResults, filterType);
        displayResults(filteredResults.slice(0, SEARCH_CONFIG.resultsPerPage));
    }
}

function filterResultsByType(results, type) {
    if (type === 'all') return results;
    return results.filter(result => result.type === type);
}

// Controles de interface
function showLoading(show) {
    loadingSpinner.style.display = show ? 'block' : 'none';
    if (show) {
        searchResults.innerHTML = '';
    }
}

function clearResults() {
    searchResults.innerHTML = '';
    resultsStats.innerHTML = '';
    pagination.innerHTML = '';
}

function displayError(message) {
    searchResults.innerHTML = `
        <div class="error-message">
            <strong>Erro na pesquisa:</strong> ${message}
        </div>
    `;
}

function showResultsPage() {
    homePage.style.display = 'none';
    resultsPage.style.display = 'block';
    resultsSearchInput.value = currentQuery;
    window.scrollTo(0, 0);
}

// Função global para voltar à página inicial
function showHomePage() {
    homePage.style.display = 'block';
    resultsPage.style.display = 'none';
    searchInput.value = '';
    searchInput.focus();
    currentQuery = '';
    currentPage = 1;
    allResults = [];
}

// Event handlers
function handleSearchKeypress(e) {
    if (e.key === 'Enter') {
        performSearch();
    }
}

function handleResultsSearchKeypress(e) {
    if (e.key === 'Enter') {
        currentQuery = resultsSearchInput.value.trim();
        currentPage = 1;
        performDuckDuckGoSearch(currentQuery);
    }
}

// Adicionar alguns estilos extras via JavaScript
const additionalStyles = `
    .featured-result {
        border-left: 3px solid #4285f4;
        padding-left: 15px;
        margin-left: -15px;
        background-color: #f8f9fa;
        padding: 15px;
        border-radius: 8px;
    }
    
    .result-icon {
        width: 16px;
        height: 16px;
        margin-right: 8px;
        vertical-align: middle;
    }
    
    .result-image {
        max-width: 200px;
        margin-top: 10px;
        border-radius: 4px;
    }
    
    .no-results {
        text-align: center;
        padding: 40px;
        color: #70757a;
    }
    
    .no-results ul {
        text-align: left;
        display: inline-block;
        margin-top: 15px;
    }
    
    .page-dots {
        padding: 8px 12px;
        color: #70757a;
    }
`;

const styleSheet = document.createElement('style');
styleSheet.textContent = additionalStyles;
document.head.appendChild(styleSheet);
