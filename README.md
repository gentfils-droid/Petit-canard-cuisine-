#!/usr/bin/env bash
set -euo pipefail

# Variables — modifiez si nécessaire
REPO="gentfils-droid/mon-repo"
BASE_BRANCH="main"                     # branche de base (ou "master" si votre repo utilise master)
NEW_BRANCH="feat/recipe-generator"     # branche à créer
FILE_PATH="index.html"                 # chemin dans le repo où écrire le fichier
COMMIT_MSG="Ajout / mise à jour de index.html — Générateur de recettes"
PR_TITLE="Ajout du générateur de recettes (index.html)"
PR_BODY="Ajout du fichier index.html avec le générateur de recettes 'La Cuisine du Petit Canard'."

# Détection outils
command -v git >/dev/null 2>&1 || { echo "git introuvable. Installez git et réessayez."; exit 1; }

# Clonage du dépôt dans un dossier temporaire
TMPDIR="$(mktemp -d)"
echo "Clonage du dépôt ${REPO} dans ${TMPDIR}..."
cd "${TMPDIR}"

# Essaye SSH d'abord, puis HTTPS si SSH échoue
if git clone "git@github.com:${REPO}.git" repo 2>/dev/null; then
    echo "Cloné via SSH."
elif git clone "https://github.com/${REPO}.git" repo 2>/dev/null; then
    echo "Cloné via HTTPS."
else
    echo "Échec du clonage. Vérifiez que le dépôt ${REPO} existe et que vous avez accès."
    exit 2
fi

cd repo

# Vérifiez que la branche de base existe
if git rev-parse --verify "origin/${BASE_BRANCH}" >/dev/null 2>&1; then
    git fetch origin "${BASE_BRANCH}"
    git checkout -b "${NEW_BRANCH}" "origin/${BASE_BRANCH}"
else
    echo "La branche de base origin/${BASE_BRANCH} n'existe pas. Essayez de définir BASE_BRANCH à la branche par défaut du dépôt (ex: main ou master)."
    echo "Branches distantes disponibles :"
    git branch -r || true
    exit 3
fi

# Écrire le fichier index.html
cat > "${FILE_PATH}" <<'INDEX_HTML'
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>La Cuisine du Petit Canard - Générateur de Recettes</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body { font-family: 'Inter', sans-serif; background-color: #f7f9fb; }
        .container-app { min-height: 100vh; }
    </style>
</head>
<body class="bg-gray-50">
    <div id="app" class="container-app mx-auto p-4 sm:p-6 lg:p-8 max-w-4xl">
        <header class="text-center mb-8">
            <h1 class="text-3xl sm:text-4xl font-extrabold text-blue-800 mb-2">La Cuisine du Petit Canard 🦆</h1>
            <p class="text-gray-600 text-lg">Bienvenue ! Partagez vos ingrédients, et le Petit Canard vous trouvera une recette. Prêt à cuisiner ?</p>
        </header>

        <section class="bg-white p-6 rounded-xl shadow-lg mb-8" aria-labelledby="ingredients-label">
            <label id="ingredients-label" for="ingredients-input" class="block text-xl font-semibold text-gray-700 mb-3">
                1. Quels ingrédients avez-vous ?
            </label>
            <textarea id="ingredients-input" rows="6"
                      class="w-full p-4 border border-gray-300 rounded-lg focus:ring-blue-500 focus:border-blue-500 transition duration-150 shadow-inner resize-none"
                      placeholder="Ex: Pâtes, Thon en conserve, Tomates cerises, Ail, Parmesan, Basilic frais..."
                      aria-describedby="ingredients-help"></textarea>
            <p id="ingredients-help" class="text-sm text-gray-500 mt-2">Saisissez les ingrédients séparés par des virgules ou sauts de ligne.</p>

            <button id="generate-button"
                    class="mt-4 w-full px-6 py-3 bg-blue-600 text-white font-bold rounded-lg shadow-md hover:bg-blue-700 transition duration-200 transform hover:scale-[1.01] focus:outline-none focus:ring-4 focus:ring-blue-500 focus:ring-opacity-50"
                    aria-live="polite">
                Générer les Idées de Repas
            </button>
        </section>

        <section id="results-section" class="hidden" aria-live="polite">
            <div id="loading-indicator" class="text-center p-8 hidden">
                <div class="animate-spin rounded-full h-12 w-12 border-t-4 border-b-4 border-blue-500 mx-auto" role="status" aria-hidden="true"></div>
                <p class="mt-4 text-lg font-medium text-blue-600">L'IA cuisine... un instant !</p>
            </div>

            <div id="results-card" class="bg-white p-6 rounded-xl shadow-xl border-t-4 border-blue-600">
                <h2 class="text-2xl font-bold text-gray-800 mb-4 flex items-center">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                         stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-6 h-6 mr-2 text-blue-600">
                        <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 15v-4H7l5-8v4h4l-5 8z"/>
                    </svg>
                    Vos Suggestions de Recettes
                </h2>
                <div id="recipe-output" class="prose max-w-none">
                    <!-- Contenu généré inséré ici -->
                </div>

                <div id="sources-output" class="mt-6 pt-4 border-t border-gray-200">
                    <p class="text-sm font-semibold text-gray-600 mb-2">Sources de l'inspiration (Google Search) :</p>
                    <ul id="source-list" class="space-y-1 text-sm text-gray-500"></ul>
                </div>
            </div>

            <div id="error-modal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50 hidden" onclick="this.classList.add('hidden')">
                <div class="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded-xl shadow-lg max-w-sm" role="alert" onclick="event.stopPropagation()">
                    <strong class="font-bold">Erreur !</strong>
                    <span id="error-message" class="block sm:inline mt-1 sm:mt-0"></span>
                    <span class="absolute top-0 bottom-0 right-0 px-4 py-3 cursor-pointer" onclick="document.getElementById('error-modal').classList.add('hidden')">
                        <svg class="fill-current h-6 w-6 text-red-500" role="button" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20"><title>Fermer</title><path d="M14.348 14.849a1.2 1.2 0 0 1-1.697 0L10 11.697l-2.651 3.152a1.2 1.2 0 1 1-1.697-1.697l3.152-2.651-3.152-2.651a1.2 1.2 0 1 1 1.697-1.697L10 8.303l2.651-3.152a1.2 1.2 0 1 1 1.697 1.697L11.697 10l3.152 2.651a1.2 1.2 0 0 1 0 1.698z"/></svg>
                    </span>
                </div>
            </div>
        </section>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Configuration Firebase (laisser vide si vous chargez via __firebase_config côté serveur)
        setLogLevel('debug');
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);
        const auth = getAuth(app);

        let userId = null;
        let isAuthReady = false;

        onAuthStateChanged(auth, async (user) => {
            if (user) {
                userId = user.uid;
            } else {
                try {
                    if (typeof __initial_auth_token !== 'undefined') {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }
                } catch (error) {
                    console.error("Erreur lors de l'authentification:", error);
                }
            }
            isAuthReady = true;
            console.log(`Authentification prête. User ID: ${userId}`);
        });

        function displayError(message) {
            const modal = document.getElementById('error-modal');
            document.getElementById('error-message').textContent = message;
            modal.classList.remove('hidden');
        }

        // Paramètres modèle / API
        const API_MODEL = 'gemini-2.5-flash-preview-09-2025';
        // Remarque importante : stockez la clé API côté serveur ou utilisez un proxy. Laisser vide côté client.
        const apiKey = ""; // Géré par l'environnement serveur idéalement

        // Requête vers l'API (backoff exponentiel)
        async function callGeminiAPI(payload, maxRetries = 5) {
            // NOTE: Vérifiez l'endpoint et les champs exacts selon la version de l'API Google Generative Language que vous utilisez.
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${API_MODEL}:generateContent?key=${apiKey}`;
            let delay = 1000;
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (response.ok) {
                        return await response.json();
                    } else if (response.status === 429 && i < maxRetries - 1) {
                        console.warn(`Tentative ${i+1}: taux limite (429). Nouvelle tentative dans ${delay/1000}s`);
                        await new Promise(r => setTimeout(r, delay));
                        delay *= 2;
                    } else {
                        const errorData = await response.json().catch(()=>({}));
                        throw new Error(`Erreur API: ${response.status} - ${errorData.error?.message || response.statusText}`);
                    }
                } catch (err) {
                    if (i < maxRetries - 1) {
                        console.error(`Tentative ${i+1} échouée, réessai dans ${delay/1000}s`, err);
                        await new Promise(r => setTimeout(r, delay));
                        delay *= 2;
                    } else {
                        throw new Error(`Échec après ${maxRetries} tentatives: ${err.message}`);
                    }
                }
            }
        }

        // Parseur Markdown simple et fiable (titres, listes, liens, paragraphes)
        function parseMarkdownToHTML(md) {
            if (!md) return '';

            // Convert CRLF to LF, trim
            const text = md.replace(/\r\n/g, '\n').trim();

            const lines = text.split('\n');
            let html = '';
            let inList = false;
            let listType = null; // 'ul' or 'ol'
            let paragraphLines = [];

            const flushParagraph = () => {
                if (paragraphLines.length === 0) return;
                const p = paragraphLines.join(' ');
                html += `<p class="mb-3">${escapeHtml(replaceLinks(p))}</p>\n`;
                paragraphLines = [];
            };

            const flushList = () => {
                if (!inList) return;
                html += `</${listType}>\n`;
                inList = false;
                listType = null;
            };

            for (let rawLine of lines) {
                const line = rawLine.trim();
                if (line === '') {
                    flushParagraph();
                    flushList();
                    continue;
                }

                // Headings: ###, ##, #
                const h3 = line.match(/^###\s+(.*)/);
                const h2 = line.match(/^##\s+(.*)/);
                const h1 = line.match(/^#\s+(.*)/);
                if (h3) { flushParagraph(); flushList(); html += `<h3 class="text-xl font-semibold mt-4 mb-2 text-gray-700">${escapeHtml(replaceLinks(h3[1]))}</h3>\n`; continue; }
                if (h2) { flushParagraph(); flushList(); html += `<h3 class="text-xl font-semibold mt-4 mb-2 text-gray-700">${escapeHtml(replaceLinks(h2[1]))}</h3>\n`; continue; }
                if (h1) { flushParagraph(); flushList(); html += `<h2 class="text-2xl font-bold mt-6 mb-3 text-blue-800">${escapeHtml(replaceLinks(h1[1]))}</h2>\n`; continue; }

                // Unordered list: - item or * item
                const ulMatch = line.match(/^[-*]\s+(.*)/);
                // Ordered list: 1. item
                const olMatch = line.match(/^\d+\.\s+(.*)/);

                if (ulMatch) {
                    flushParagraph();
                    if (!inList) {
                        inList = true;
                        listType = 'ul';
                        html += `<ul class="list-disc list-inside ml-4 space-y-1 mb-4">\n`;
                    } else if (listType !== 'ul') {
                        flushList();
                        inList = true;
                        listType = 'ul';
                        html += `<ul class="list-disc list-inside ml-4 space-y-1 mb-4">\n`;
                    }
                    html += `<li>${escapeHtml(replaceLinks(ulMatch[1]))}</li>\n`;
                    continue;
                } else if (olMatch) {
                    flushParagraph();
                    if (!inList) {
                        inList = true;
                        listType = 'ol';
                        html += `<ol class="list-decimal list-inside ml-4 space-y-1 mb-4">\n`;
                    } else if (listType !== 'ol') {
                        flushList();
                        inList = true;
                        listType = 'ol';
                        html += `<ol class="list-decimal list-inside ml-4 space-y-1 mb-4">\n`;
                    }
                    html += `<li>${escapeHtml(replaceLinks(olMatch[1]))}</li>\n`;
                    continue;
                }

                // Otherwise, collect as paragraph text (allow blank lines separate paragraphs)
                paragraphLines.push(line);
            }

            flushParagraph();
            flushList();

            return html;
        }

        // Replace markdown-style links [text](url) with anchor tags (keeps raw if malformed)
        function replaceLinks(text) {
            return text.replace(/\[([^\]]+)\]\((https?:\/\/[^\s)]+)\)/g, (m, label, url) => {
                const safe = escapeHtml(label);
                const u = escapeHtml(url);
                return `<a href="${u}" target="_blank" rel="noopener noreferrer" class="text-blue-500 hover:text-blue-700 underline">${safe}</a>`;
            });
        }

        // Very small escape helper to avoid HTML injection
        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        // Format and insert the recipe text
        function formatRecipeText(text) {
            return parseMarkdownToHTML(text);
        }

        // Génération des recettes
        let running = false;
        async function generateRecipes() {
            if (running) return;
            const ingredientsInput = document.getElementById('ingredients-input');
            const ingredients = ingredientsInput.value.trim();
            const resultsSection = document.getElementById('results-section');
            const loadingIndicator = document.getElementById('loading-indicator');
            const recipeOutput = document.getElementById('recipe-output');
            const sourceList = document.getElementById('source-list');
            const button = document.getElementById('generate-button');

            if (!ingredients) {
                displayError("Veuillez saisir au moins un ingrédient pour obtenir des suggestions.");
                return;
            }

            running = true;
            button.disabled = true;
            button.classList.add('opacity-60', 'cursor-not-allowed');
            resultsSection.classList.remove('hidden');
            loadingIndicator.classList.remove('hidden');
            recipeOutput.innerHTML = '';
            sourceList.innerHTML = '';

            try {
                // Prompt system et user
                const systemPrompt = `
Agis comme un chef professionnel et un générateur de recettes.
En te basant uniquement sur les ingrédients fournis par l'utilisateur, génère trois idées de recettes créatives et réalisables.
Pour chaque idée, donne le nom de la recette, une brève description (1 phrase) et 3 à 5 étapes clés.
Les suggestions doivent être pratiques, délicieuses et utiliser au maximum les ingrédients listés.
Réponds en français.
                `.trim();

                const userQuery = `Voici la liste des ingrédients dans ma cuisine : ${ingredients}. Propose-moi trois idées de repas.`;

                // Payload : Vérifiez la compatibilité avec votre version de l'API.
                // Remarque : l'usage d'outils comme "google_search" nécessite un accès particulier.
                const payload = {
                    contents: [{ parts: [{ text: userQuery }] }],
                    systemInstruction: { parts: [{ text: systemPrompt }] },
                    // tools: [{ "google_search": {} }], // <-- activer seulement si vous avez l'accès aux tools via l'API
                };

                const result = await callGeminiAPI(payload);

                const candidate = result?.candidates?.[0];
                if (candidate && candidate.content?.parts?.[0]?.text) {
                    const text = candidate.content.parts[0].text;
                    recipeOutput.innerHTML = formatRecipeText(text);

                    // Extraction des sources si disponibles
                    let sources = [];
                    const groundingMetadata = candidate.groundingMetadata;
                    if (groundingMetadata && groundingMetadata.groundingAttributions) {
                        sources = groundingMetadata.groundingAttributions
                            .map(attribution => ({
                                uri: attribution.web?.uri,
                                title: attribution.web?.title,
                            }))
                            .filter(s => s.uri && s.title);
                    }

                    if (sources.length > 0) {
                        sourceList.innerHTML = sources.map(s => `<li><a href="${escapeHtml(s.uri)}" target="_blank" rel="noopener noreferrer" class="text-blue-500 hover:text-blue-700 underline">${escapeHtml(s.title)}</a></li>`).join('');
                    } else {
                        sourceList.innerHTML = `<li>Aucune source spécifique n'a été utilisée pour cette réponse (basée sur la connaissance interne du modèle).</li>`;
                    }
                } else {
                    throw new Error("La réponse de l'IA est vide ou n'a pas pu être traitée.");
                }
            } catch (error) {
                console.error("Erreur lors de la génération de recettes:", error);
                displayError(`Impossible de générer les recettes. Détails : ${error.message}`);
                recipeOutput.innerHTML = `<p class="text-red-600">Désolé, une erreur est survenue lors de la récupération de vos recettes. Veuillez réessayer.</p>`;
                sourceList.innerHTML = '';
            } finally {
                loadingIndicator.classList.add('hidden');
                running = false;
                button.disabled = false;
                button.classList.remove('opacity-60', 'cursor-not-allowed');
            }
        }

        // Assignation d'événements
        document.getElementById('generate-button').addEventListener('cli# Petit-canard-cuisine-
Application de recettes de cuisine automatique 
