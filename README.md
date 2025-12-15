import React, { useState, useRef, useEffect } from 'react';
import { Camera, MessageSquare, FileText, Upload, Check, AlertTriangle, Send, X, Loader2, Info } from 'lucide-react';

const App = () => {
  const [activeTab, setActiveTab] = useState('poster');
  const [apiKey, setApiKey] = useState(""); // API Key is injected by the environment usually

  // --- STATE POUR LE SCANNER (VISION) ---
  const [selectedImage, setSelectedImage] = useState(null);
  const [imageAnalysis, setImageAnalysis] = useState(null);
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const fileInputRef = useRef(null);

  // --- STATE POUR LE CHAT (TEXTE) ---
  const [chatHistory, setChatHistory] = useState([
    { role: 'model', text: "Bonjour ! Je suis l'assistant facturation BOGACKI. Une question sur un dossier (ALD, AT, Mutuelle) ?" }
  ]);
  const [chatInput, setChatInput] = useState("");
  const [isChatting, setIsChatting] = useState(false);
  const chatEndRef = useRef(null);

  useEffect(() => {
    chatEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [chatHistory]);

  // --- FONCTIONS GEMINI API ---

  // 1. Vision : Analyse de la carte mutuelle
  const analyzeImage = async () => {
    if (!selectedImage) return;
    setIsAnalyzing(true);
    setImageAnalysis(null);

    try {
      // Conversion de l'image en base64 pour l'API
      const base64Image = selectedImage.split(',')[1];
      
      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-image-preview:generateContent?key=${apiKey}`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          contents: [{
            parts: [
              { text: "Tu es un assistant administratif pour des ambulanciers. Analyse cette image. 1) Est-ce que cela ressemble à une carte de mutuelle/tiers-payant ? 2) L'image est-elle nette et lisible pour une facturation ? 3) Vois-tu une date de validité ? Réponds de manière concise avec des emojis." },
              {
                inlineData: {
                  mimeType: "image/png", // On assume PNG/JPEG générique ici pour l'exemple
                  data: base64Image
                }
              }
            ]
          }]
        })
      });

      const data = await response.json();
      if (data.candidates && data.candidates[0].content) {
        setImageAnalysis(data.candidates[0].content.parts[0].text);
      } else {
        setImageAnalysis("Erreur: Impossible d'analyser l'image. Vérifiez votre connexion.");
      }
    } catch (error) {
      console.error(error);
      setImageAnalysis("Erreur technique lors de l'appel à l'IA.");
    } finally {
      setIsAnalyzing(false);
    }
  };

  // 2. Texte : Chat Assistant
  const sendMessage = async () => {
    if (!chatInput.trim()) return;
    
    const userMsg = { role: 'user', text: chatInput };
    setChatHistory(prev => [...prev, userMsg]);
    setChatInput("");
    setIsChatting(true);

    try {
      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{
            parts: [{ 
              text: `Tu es un expert en facturation de transport sanitaire (ambulances) en France. 
              Règles de base : 
              - ALD/AT/CMU(C2S) = 100% (pas besoin de mutuelle sauf cas particuliers, mais on prend par précaution).
              - Le reste = besoin de mutuelle.
              - Carte vitale ne suffit pas si pas de droits ouverts à 100%.
              Réponds brièvement aux questions des ambulanciers.
              Question: ${chatInput}` 
            }]
          }]
        })
      });

      const data = await response.json();
      let botResponse = "Désolé, je n'ai pas compris.";
      
      if (data.candidates && data.candidates[0].content) {
        botResponse = data.candidates[0].content.parts[0].text;
      }
      
      setChatHistory(prev => [...prev, { role: 'model', text: botResponse }]);
    } catch (error) {
      setChatHistory(prev => [...prev, { role: 'model', text: "Erreur de connexion avec le cerveau de l'IA." }]);
    } finally {
      setIsChatting(false);
    }
  };

  // --- GESTION FICHIERS ---
  const handleFileChange = (event) => {
    const file = event.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onloadend = () => {
        setSelectedImage(reader.result);
        setImageAnalysis(null);
      };
      reader.readAsDataURL(file);
    }
  };

  // --- COMPOSANTS UI ---
  const NavButton = ({ id, icon: Icon, label }) => (
    <button 
      onClick={() => setActiveTab(id)}
      className={`flex flex-col items-center justify-center p-3 w-full transition-colors ${
        activeTab === id 
        ? 'text-[#003366] bg-[#FFF9C4] border-t-4 border-[#003366]' 
        : 'text-gray-500 hover:bg-gray-100'
      }`}
    >
      <Icon size={24} />
      <span className="text-xs font-bold mt-1">{label}</span>
    </button>
  );

  return (
    <div className="flex flex-col h-screen bg-gray-50 font-sans max-w-md mx-auto shadow-2xl overflow-hidden">
      
      {/* HEADER */}
      <header className="bg-[#003366] text-white p-4 text-center shadow-md z-10">
        <h1 className="text-xl font-black tracking-widest uppercase">AMBULANCE BOGACKI</h1>
        <p className="text-xs text-blue-200 mt-1">Compagnon Digital Équipage</p>
      </header>

      {/* CONTENU PRINCIPAL */}
      <main className="flex-1 overflow-y-auto p-4">
        
        {/* --- ONGLET 1 : AFFICHE (PROCÉDURE) --- */}
        {activeTab === 'poster' && (
          <div className="space-y-6 animate-fadeIn">
            <div className="bg-[#D32F2F] text-white p-6 rounded-xl text-center shadow-lg transform hover:scale-[1.02] transition-transform">
              <h2 className="text-3xl font-black mb-1">RAPPEL FACTU</h2>
              <p className="font-medium text-red-100">Procédure Obligatoire</p>
            </div>

            <div className="bg-[#fff5f5] border-2 border-dashed border-[#D32F2F] p-4 rounded-lg text-center">
              <p className="text-gray-700 font-medium">CONCERNE TOUS LES PATIENTS</p>
              <p className="text-2xl font-black text-[#D32F2F] my-1">NON À 100%</p>
              <p className="text-xs text-gray-500">(Hors ALD - Hors AT - Hors C2S/CMU)</p>
            </div>

            <div className="grid grid-cols-2 gap-4">
              <div className="bg-white p-4 rounded-xl shadow-sm border border-gray-100 text-center">
                <div className="w-16 h-16 bg-[#003366] rounded-full flex items-center justify-center text-3xl mx-auto mb-3">💳</div>
                <h3 className="text-[#003366] font-bold">1. RÉCLAMER</h3>
                <p className="text-xs text-gray-500">Carte de Mutuelle</p>
              </div>
              <div className="bg-white p-4 rounded-xl shadow-sm border border-gray-100 text-center">
                <div className="w-16 h-16 bg-[#003366] rounded-full flex items-center justify-center text-3xl mx-auto mb-3">📸</div>
                <h3 className="text-[#003366] font-bold">2. PHOTO</h3>
                <p className="text-xs text-gray-500">Nette & Lisible</p>
              </div>
            </div>

            <div className="bg-[#003366] text-white p-5 rounded-xl text-center">
              <div className="flex items-center justify-center gap-2 mb-2 text-[#FFC107]">
                <Info size={24} />
                <span className="font-bold text-lg">LE RÉFLEXE</span>
              </div>
              <p className="italic text-blue-100 text-sm">
                "Je ne vois pas écrit <strong className="text-white">100%</strong> ou <strong className="text-white">ALD</strong> sur la carte Vitale ?<br/>
                👉 <strong className="text-[#FFC107]">JE PRENDS LA PHOTO DE LA MUTUELLE.</strong>"
              </p>
            </div>
          </div>
        )}

        {/* --- ONGLET 2 : SCANNER (VISION IA) --- */}
        {activeTab === 'scanner' && (
          <div className="space-y-4 animate-fadeIn">
            <h2 className="text-xl font-bold text-[#003366] flex items-center gap-2">
              <Camera className="text-[#D32F2F]" />
              Vérificateur de Carte
            </h2>
            <p className="text-sm text-gray-600">
              Prenez une photo de la mutuelle. L'IA vérifiera si elle est lisible pour la facturation.
            </p>

            <div 
              onClick={() => fileInputRef.current.click()}
              className="border-4 border-dashed border-gray-300 rounded-xl h-48 flex flex-col items-center justify-center cursor-pointer hover:bg-gray-50 hover:border-[#003366] transition-colors relative overflow-hidden bg-white"
            >
              {selectedImage ? (
                <img src={selectedImage} alt="Preview" className="w-full h-full object-contain" />
              ) : (
                <>
                  <Upload className="text-gray-400 mb-2" size={40} />
                  <span className="text-gray-500 font-medium">Toucher pour prendre une photo</span>
                </>
              )}
              <input 
                type="file" 
                ref={fileInputRef} 
                onChange={handleFileChange} 
                accept="image/*" 
                capture="environment"
                className="hidden" 
              />
            </div>

            {selectedImage && (
              <button
                onClick={analyzeImage}
                disabled={isAnalyzing}
                className="w-full bg-[#003366] text-white py-3 rounded-lg font-bold shadow-md hover:bg-blue-900 flex items-center justify-center gap-2"
              >
                {isAnalyzing ? <Loader2 className="animate-spin" /> : <span className="flex items-center gap-2">✨ Analyser avec Gemini</span>}
              </button>
            )}

            {imageAnalysis && (
              <div className="bg-white border-l-4 border-[#003366] p-4 rounded shadow-sm mt-4">
                <h3 className="font-bold text-[#003366] mb-2 flex items-center gap-2">
                  <Check size={18} /> Rapport d'analyse :
                </h3>
                <div className="text-sm text-gray-800 whitespace-pre-wrap">
                  {imageAnalysis}
                </div>
              </div>
            )}
          </div>
        )}

        {/* --- ONGLET 3 : ASSISTANT (CHAT IA) --- */}
        {activeTab === 'assistant' && (
          <div className="flex flex-col h-full animate-fadeIn">
            <div className="flex-1 bg-white rounded-xl shadow-inner p-4 mb-4 overflow-y-auto border border-gray-200">
              {chatHistory.map((msg, idx) => (
                <div key={idx} className={`mb-3 flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                  <div className={`max-w-[85%] p-3 rounded-2xl text-sm ${
                    msg.role === 'user' 
                    ? 'bg-[#003366] text-white rounded-tr-none' 
                    : 'bg-gray-100 text-gray-800 rounded-tl-none border border-gray-200'
                  }`}>
                    {msg.text}
                  </div>
                </div>
              ))}
              {isChatting && (
                <div className="flex justify-start mb-3">
                  <div className="bg-gray-100 p-3 rounded-2xl rounded-tl-none flex items-center gap-2">
                    <Loader2 size={16} className="animate-spin text-gray-500" />
                    <span className="text-xs text-gray-500">Gemini réfléchit...</span>
                  </div>
                </div>
              )}
              <div ref={chatEndRef} />
            </div>

            <div className="flex gap-2">
              <input
                type="text"
                value={chatInput}
                onChange={(e) => setChatInput(e.target.value)}
                placeholder="Ex: Patient ALD mais carte périmée..."
                className="flex-1 border border-gray-300 rounded-full px-4 py-2 focus:outline-none focus:ring-2 focus:ring-[#003366] text-sm"
                onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
              />
              <button 
                onClick={sendMessage}
                disabled={!chatInput.trim() || isChatting}
                className="bg-[#D32F2F] text-white p-2 rounded-full shadow hover:bg-red-700 disabled:opacity-50"
              >
                <Send size={20} />
              </button>
            </div>
          </div>
        )}
      </main>

      {/* NAVIGATION BASSE */}
      <nav className="bg-white border-t border-gray-200 flex justify-between safe-area-bottom">
        <NavButton id="poster" icon={FileText} label="Procédure" />
        <NavButton id="scanner" icon={Camera} label="Scanner" />
        <NavButton id="assistant" icon={MessageSquare} label="Assistant" />
      </nav>
    </div>
  );
};

export default App;