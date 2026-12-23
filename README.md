# FALA-OU-ENFRENTE
🔥 FALA OU ENFRENTE 🔥  Prepare-se para testar sua coragem, sinceridade e criatividade! Responda perguntas inesperadas ou encare desafios malucos com seus amigos. Cada rodada é uma surpresa, cada escolha pode render boas risadas e momentos inesquecíveis. Será que você tem coragem de falar a verdade ou vai fugir do desafio? 🎭
import os, textwrap, zipfile

root = "/mnt/data/fala-ou-enfrenta"
os.makedirs(root, exist_ok=True)
files = {
"package.json": r'''{
  "name": "fala-ou-enfrenta",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "concurrently \"npm:server\" \"npm:client\"",
    "client": "vite --host 0.0.0.0",
    "server": "node server/index.js",
    "build": "vite build",
    "start": "node server/index.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.21.2",
    "lucide-react": "^0.468.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "socket.io": "^4.8.1",
    "socket.io-client": "^4.8.1",
    "three": "^0.172.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "concurrently": "^9.1.2",
    "vite": "^6.0.5"
  }
}''',
"index.html": r'''<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content="#090909" />
    <title>Fala ou Enfrenta</title>
  </head>
  <body><div id="root"></div><script type="module" src="/src/main.jsx"></script></body>
</html>''',
"vite.config.js": r'''import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
export default defineConfig({ plugins: [react()], server: { port: 5173 } });''',
"server/index.js": r'''import express from "express";
import cors from "cors";
import { createServer } from "node:http";
import { Server } from "socket.io";
import { randomBytes } from "node:crypto";

const app = express();
app.use(cors());
app.use(express.json({ limit: "2mb" }));
const httpServer = createServer(app);
const io = new Server(httpServer, { cors: { origin: "*" } });
const rooms = new Map();

const code = () => randomBytes(3).toString("hex").toUpperCase();
const publicRoom = (room) => ({
  code: room.code, hostId: room.hostId, status: room.status,
  round: room.round, players: [...room.players.values()],
  bottle: room.bottle, prompt: room.prompt, votes: room.votes,
  history: room.history
});
function emitRoom(room) { io.to(room.code).emit("room:update", publicRoom(room)); }
function cleanName(value) {
  return String(value || "Jogador").trim().slice(0, 18) || "Jogador";
}

io.on("connection", socket => {
  socket.on("room:create", ({ name, avatar }, done = () => {}) => {
    let roomCode; do { roomCode = code(); } while (rooms.has(roomCode));
    const player = { id: socket.id, name: cleanName(name), avatar: avatar || "", isHost: true, connected: true };
    const room = {
      code: roomCode, hostId: socket.id, status: "lobby", round: 0,
      players: new Map([[socket.id, player]]), bottle: null, prompt: null,
      votes: {}, history: []
    };
    rooms.set(roomCode, room); socket.join(roomCode);
    done({ ok: true, room: publicRoom(room) }); emitRoom(room);
  });

  socket.on("room:join", ({ code: rawCode, name, avatar }, done = () => {}) => {
    const room = rooms.get(String(rawCode || "").toUpperCase());
    if (!room) return done({ ok: false, error: "Sala não encontrada." });
    if (room.status !== "lobby") return done({ ok: false, error: "A partida já começou." });
    if (room.players.size >= 12) return done({ ok: false, error: "Sala cheia (máximo de 12 jogadores)." });
    const player = { id: socket.id, name: cleanName(name), avatar: avatar || "", isHost: false, connected: true };
    room.players.set(socket.id, player); socket.join(room.code);
    done({ ok: true, room: publicRoom(room) }); emitRoom(room);
  });

  socket.on("game:start", () => {
    const room = [...rooms.values()].find(r => r.players.has(socket.id));
    if (!room || room.hostId !== socket.id || room.players.size < 2) return;
    room.status = "playing"; room.round = 0; emitRoom(room);
  });

  socket.on("bottle:spin", () => {
    const room = [...rooms.values()].find(r => r.players.has(socket.id));
    if (!room || room.status !== "playing" || room.prompt) return;
    const players = [...room.players.values()];
    if (players.length < 2) return;
    const targetIndex = Math.floor(Math.random() * players.length);
    const askerIndex = (targetIndex + 1 + Math.floor(Math.random() * (players.length - 1))) % players.length;
    room.bottle = { targetId: players[targetIndex].id, askerId: players[askerIndex].id, spinId: randomBytes(4).toString("hex") };
    room.round += 1; room.votes = {}; emitRoom(room);
    io.to(room.code).emit("bottle:spun", room.bottle);
  });

  socket.on("prompt:submit", ({ kind, text }) => {
    const room = [...rooms.values()].find(r => r.players.has(socket.id));
    if (!room || !room.bottle || room.prompt) return;
    const askerId = room.bottle.askerId;
    if (socket.id !== askerId) return;
    const value = String(text || "").trim().slice(0, 300);
    if (!value || !["truth", "dare"].includes(kind)) return;
    room.prompt = { kind, text: value, askerId, targetId: room.bottle.targetId, status: "voting" };
    room.votes = {}; emitRoom(room);
  });

  socket.on("prompt:vote", ({ approve }) => {
    const room = [...rooms.values()].find(r => r.players.has(socket.id));
    if (!room || !room.prompt || room.prompt.status !== "voting") return;
    if (socket.id === room.prompt.askerId || socket.id === room.prompt.targetId) return;
    room.votes[socket.id] = Boolean(approve);
    const eligible = [...room.players.keys()].filter(id => id !== room.prompt.askerId && id !== room.prompt.targetId);
    const yes = Object.values(room.votes).filter(Boolean).length;
    const no = Object.values(room.votes).filter(v => !v).length;
    if (eligible.length && eligible.every(id => id in room.votes)) {
      room.prompt.status = yes > no ? "approved" : "rejected";
      emitRoom(room);
    } else emitRoom(room);
  });

  socket.on("prompt:finish", ({ completed }) => {
    const room = [...rooms.values()].find(r => r.players.has(socket.id));
    if (!room?.prompt || socket.id !== room.prompt.targetId) return;
    room.history.unshift({
      round: room.round, kind: room.prompt.kind, text: room.prompt.text,
      asker: room.players.get(room.prompt.askerId)?.name || "Jogador",
      target: room.players.get(room.prompt.targetId)?.name || "Jogador",
      completed: Boolean(completed)
    });
    room.history = room.history.slice(0, 30);
    room.prompt = null; room.bottle = null; room.votes = {}; emitRoom(room);
  });

  socket.on("chat:send", ({ text }) => {
    const room = [...rooms.values()].find(r => r.players.has(socket.id));
    const message = String(text || "").trim().slice(0, 250);
    if (!room || !message) return;
    io.to(room.code).emit("chat:message", {
      id: randomBytes(4).toString("hex"), name: room.players.get(socket.id).name,
      text: message, at: Date.now()
    });
  });

  socket.on("disconnect", () => {
    for (const room of rooms.values()) {
      if (!room.players.has(socket.id)) continue;
      room.players.delete(socket.id);
      if (room.hostId === socket.id) {
        const next = room.players.keys().next().value;
        if (next) { room.hostId = next; room.players.get(next).isHost = true; }
        else { rooms.delete(room.code); continue; }
      }
      if (room.players.size === 0) rooms.delete(room.code);
      else emitRoom(room);
    }
  });
});

app.get("/health", (_req, res) => res.json({ ok: true, app: "Fala ou Enfrenta" }));
const PORT = process.env.PORT || 3001;
httpServer.listen(PORT, "0.0.0.0", () => console.log(`Servidor ativo em http://localhost:${PORT}`));''',
"src/main.jsx": r'''import React from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./style.css";
createRoot(document.getElementById("root")).render(<React.StrictMode><App /></React.StrictMode>);''',
"src/App.jsx": r'''import React, { useEffect, useMemo, useRef, useState } from "react";
import { io } from "socket.io-client";
import * as THREE from "three";
import { Copy, Settings, MessageCircle, RotateCw, Users, ArrowLeft, Volume2 } from "lucide-react";

const SERVER = import.meta.env.VITE_SERVER_URL || "http://localhost:3001";
const socket = io(SERVER, { autoConnect: true });
const initials = name => (name || "?").slice(0, 2).toUpperCase();

function Bottle3D({ spinning, spinKey }) {
  const mount = useRef(null);
  const spinRef = useRef(spinning);
  useEffect(() => { spinRef.current = spinning; }, [spinning]);
  useEffect(() => {
    const host = mount.current; if (!host) return;
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(35, host.clientWidth / 240, .1, 100);
    camera.position.set(0, 2.5, 7);
    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setSize(host.clientWidth, 240); host.appendChild(renderer.domElement);
    const bottle = new THREE.Group();
    const glass = new THREE.MeshPhysicalMaterial({ color: 0x1c9b60, roughness: .2, metalness: .15, transmission: .12, transparent: true, opacity: .95 });
    const body = new THREE.Mesh(new THREE.CylinderGeometry(.42, .48, 1.65, 48), glass);
    body.position.y = -.05; bottle.add(body);
    const shoulder = new THREE.Mesh(new THREE.CylinderGeometry(.15, .42, .42, 48), glass);
    shoulder.position.y = 1; bottle.add(shoulder);
    const neck = new THREE.Mesh(new THREE.CylinderGeometry(.13, .15, .48, 32), glass);
    neck.position.y = 1.43; bottle.add(neck);
    const cap = new THREE.Mesh(new THREE.CylinderGeometry(.15, .15, .16, 32), new THREE.MeshStandardMaterial({ color: 0xd7d7d7, metalness: .8, roughness: .25 }));
    cap.position.y = 1.75; bottle.add(cap);
    const label = new THREE.Mesh(new THREE.CylinderGeometry(.433, .48, .55, 48, 1, true), new THREE.MeshStandardMaterial({ color: 0xece8dc, roughness: .8 }));
    label.position.y = -.1; bottle.add(label);
    const ring = new THREE.Mesh(new THREE.TorusGeometry(.5, .025, 12, 48), new THREE.MeshStandardMaterial({ color: 0xc4a35a, metalness: .7 }));
    ring.rotation.x = Math.PI / 2; ring.position.y = .25; bottle.add(ring);
    scene.add(bottle);
    scene.add(new THREE.HemisphereLight(0xffffff, 0x253044, 2));
    const light = new THREE.DirectionalLight(0xffffff, 3); light.position.set(3, 5, 4); scene.add(light);
    const floor = new THREE.Mesh(new THREE.CircleGeometry(2.3, 64), new THREE.MeshBasicMaterial({ color: 0x171717, transparent: true, opacity: .5 }));
    floor.rotation.x = -Math.PI / 2; floor.position.y = -1.2; scene.add(floor);
    let frame, velocity = 0, target = 0, lastSpin = spinKey;
    const animate = () => {
      frame = requestAnimationFrame(animate);
      if (spinRef.current) velocity = Math.min(velocity + .012, .42);
      else velocity *= .965;
      if (Math.abs(velocity) > .001) bottle.rotation.y += velocity;
      if (lastSpin !== spinKey) { lastSpin = spinKey; velocity = .42; }
      bottle.rotation.z = Math.sin(performance.now() / 900) * .025;
      renderer.render(scene, camera);
    };
    animate();
    const resize = () => { if (!host.clientWidth) return; camera.aspect = host.clientWidth / 240; camera.updateProjectionMatrix(); renderer.setSize(host.clientWidth, 240); };
    window.addEventListener("resize", resize);
    return () => { cancelAnimationFrame(frame); window.removeEventListener("resize", resize); renderer.dispose(); host.removeChild(renderer.domElement); };
  }, [spinKey]);
  return <div className="bottle-wrap"><div ref={mount} className="bottle-canvas"/><span className="bottle-pointer">▼</span></div>;
}

export default function App() {
  const [screen, setScreen] = useState("home");
  const [name, setName] = useState(localStorage.getItem("foe-name") || "");
  const [avatar, setAvatar] = useState(localStorage.getItem("foe-avatar") || "");
  const [roomCode, setRoomCode] = useState("");
  const [room, setRoom] = useState(null);
  const [spinning, setSpinning] = useState(false);
  const [spinKey, setSpinKey] = useState(0);
  const [kind, setKind] = useState("truth");
  const [promptText, setPromptText] = useState("");
  const [chatText, setChatText] = useState("");
  const [messages, setMessages] = useState([]);
  const [error, setError] = useState("");
  const [settingsOpen, setSettingsOpen] = useState(false);
  const [sound, setSound] = useState(true);
  const chatEnd = useRef(null);
  const me = room?.players?.find(p => p.id === socket.id);
  const target = room?.players?.find(p => p.id === room?.bottle?.targetId);
  const asker = room?.players?.find(p => p.id === room?.bottle?.askerId);
  const prompt = room?.prompt;
  const eligible = room?.players?.filter(p => p.id !== prompt?.askerId && p.id !== prompt?.targetId) || [];
  const voted = prompt && Object.prototype.hasOwnProperty.call(room.votes || {}, socket.id);
  const yes = Object.values(room?.votes || {}).filter(Boolean).length;
  const no = Object.values(room?.votes || {}).filter(v => !v).length;

  useEffect(() => {
    const update = r => { setRoom(r); setSpinning(false); };
    const spun = () => { setSpinning(true); setSpinKey(k => k + 1); };
    const chat = m => setMessages(old => [...old.slice(-80), m]);
    socket.on("room:update", update); socket.on("bottle:spun", spun); socket.on("chat:message", chat);
    return () => { socket.off("room:update", update); socket.off("bottle:spun", spun); socket.off("chat:message", chat); };
  }, []);
  useEffect(() => { chatEnd.current?.scrollIntoView({ behavior: "smooth" }); }, [messages]);

  const saveProfile = () => {
    if (!name.trim()) return setError("Digite um apelido para continuar.");
    localStorage.setItem("foe-name", name.trim()); localStorage.setItem("foe-avatar", avatar);
    setError(""); setScreen("choose");
  };
  const readAvatar = e => {
    const file = e.target.files?.[0]; if (!file) return;
    if (!file.type.startsWith("image/")) return setError("Escolha um arquivo de imagem.");
    if (file.size > 1_500_000) return setError("A imagem deve ter no máximo 1,5 MB.");
    const reader = new FileReader(); reader.onload = () => setAvatar(String(reader.result)); reader.readAsDataURL(file);
  };
  const createRoom = () => socket.emit("room:create", { name, avatar }, result => {
    if (!result.ok) return setError(result.error);
    setRoom(result.room); setScreen("lobby"); setError("");
  });
  const joinRoom = () => socket.emit("room:join", { code: roomCode, name, avatar }, result => {
    if (!result.ok) return setError(result.error);
    setRoom(result.room); setScreen("lobby"); setError("");
  });
  const copyCode = async () => { try { await navigator.clipboard.writeText(room.code); setError("Código copiado!"); } catch { setError(`Código da sala: ${room.code}`); } };
  const sendPrompt = () => {
    if (!promptText.trim()) return setError("Escreva uma pergunta ou desafio.");
    socket.emit("prompt:submit", { kind, text: promptText }); setPromptText(""); setError("");
  };
  const sendChat = e => { e.preventDefault(); socket.emit("chat:send", { text: chatText }); setChatText(""); };
  const isMyTurnToAsk = me?.id === room?.bottle?.askerId;
  const isTarget = me?.id === room?.bottle?.targetId;
  const isHost = me?.id === room?.hostId;

  return <main className="app-shell">
    <header className="topbar"><button className="brand" onClick={() => { setScreen("home"); setRoom(null); }}> <span className="brand-mark">F</span><span>FALA <b>OU</b> ENFRENTA</span></button>
      {room && <div className="top-code">SALA <b>{room.code}</b><button onClick={copyCode} title="Copiar código"><Copy size={15}/></button></div>}
      <button className="icon-btn" onClick={() => setSettingsOpen(v => !v)} aria-label="Opções"><Settings size={19}/></button>
    </header>

    {screen === "home" && <section className="hero">
      <div className="eyebrow">A RODA VAI COMEÇAR</div><h1>FALA OU<br/><em>ENFRENTA.</em></h1>
      <p>Uma garrafa. Uma escolha. Coragem para falar ou enfrentar.</p>
      <div className="hero-actions"><button className="primary" onClick={() => setScreen("profile")}>COMEÇAR JOGO <span>→</span></button><button className="secondary" onClick={() => setScreen("profile")}>SALA PRIVADA</button></div>
      <div className="hero-bottle"><Bottle3D spinning={false} spinKey={0}/></div>
      <div className="hero-foot"><span>01 — REÚNA A GALERA</span><span>02 — GIRE A GARRAFA</span><span>03 — FALE OU ENFRENTE</span></div>
    </section>}

    {screen === "profile" && <section className="panel narrow"><button className="back" onClick={() => setScreen("home")}><ArrowLeft size={16}/> VOLTAR</button><div className="eyebrow">ANTES DE COMEÇAR</div><h2>Quem é você?</h2><p className="muted">Escolha como vai aparecer para seus amigos.</p>
      <label className="avatar-upload">{avatar ? <img src={avatar}/> : <span>{initials(name || "EU")}</span>}<small>＋ FOTO</small><input type="file" accept="image/*" onChange={readAvatar}/></label>
      <label className="field-label">SEU APELIDO</label><input className="text-input" maxLength="18" placeholder="Ex.: Scott" value={name} onChange={e => setName(e.target.value)}/>
      <button className="primary full" onClick={saveProfile}>CONTINUAR →</button>{error && <p className="error">{error}</p>}
    </section>}

    {screen === "choose" && <section className="panel narrow"><button className="back" onClick={() => setScreen("profile")}><ArrowLeft size={16}/> VOLTAR</button><div className="eyebrow">ESCOLHA COMO JOGAR</div><h2>Chame a galera.</h2><button className="choice-card" onClick={createRoom}><b>＋ Criar sala privada</b><span>Gere um código e convide seus amigos.</span></button><div className="join-row"><input className="text-input" placeholder="CÓDIGO DA SALA" maxLength="6" value={roomCode} onChange={e => setRoomCode(e.target.value.toUpperCase())}/><button className="primary" onClick={joinRoom}>ENTRAR</button></div>{error && <p className="error">{error}</p>}</section>}

    {screen === "lobby" && room && <section className="game-layout"><div className="game-main"><div className="eyebrow">SALA DE ESPERA</div><h2>Todo mundo <em>na roda.</em></h2><div className="player-grid">{room.players.map(p => <div className="player-card" key={p.id}><Avatar player={p}/><b>{p.name}</b>{p.isHost && <small>ANFITRIÃO</small>}</div>)}</div><div className="lobby-footer"><span><Users size={16}/> {room.players.length}/12 jogadores</span>{isHost ? <button className="primary" disabled={room.players.length < 2} onClick={() => socket.emit("game:start")}>INICIAR PARTIDA →</button> : <span className="muted">Aguardando o anfitrião iniciar...</span>}</div>{room.players.length < 2 && <p className="muted tiny">Convide pelo código da sala. São necessários pelo menos 2 jogadores.</p>}</div></section>}

    {screen === "lobby" && room?.status === "playing" && <section className="game-layout">
      <div className="game-main"><div className="roundline"><span className="eyebrow">RODADA {room.round + (room.bottle ? 0 : 1)}</span><span className="live-dot"> AO VIVO</span></div>
        {!room.bottle && !prompt && <><h2>A sorte está <em>lançada.</em></h2><Bottle3D spinning={false} spinKey={spinKey}/><button className="primary spin-button" onClick={() => socket.emit("bottle:spin")}><RotateCw size={18}/> GIRAR GARRAFA</button></>}
        {room.bottle && <><div className="selected-row"><div><small>QUEM RESPONDE</small><Avatar player={target}/><b>{target?.name || "Jogador"}</b></div><div className="versus">×</div><div><small>QUEM PERGUNTA</small><Avatar player={asker}/><b>{asker?.name || "Jogador"}</b></div></div><Bottle3D spinning={spinning} spinKey={spinKey}/></>}
        {room.bottle && !prompt && isTarget && <div className="decision"><h3>VERDADE OU DESAFIO?</h3><p>Escolha o que você prefere.</p><div className="choice-buttons"><button onClick={() => setKind("truth")} className={kind === "truth" ? "selected" : ""}>VERDADE</button><button onClick={() => setKind("dare")} className={kind === "dare" ? "selected" : ""}>DESAFIO</button></div><span className="muted tiny">Sua escolha: {kind === "truth" ? "Verdade" : "Desafio"}</span><button className="primary full" onClick={() => setError("Escolha registrada. Aguarde o próximo passo.")}>CONFIRMAR ESCOLHA</button></div>}
        {room.bottle && !prompt && !isTarget && <p className="muted center">Aguardando {target?.name} escolher verdade ou desafio...</p>}
        {prompt && <div className="prompt-card"><div className="eyebrow">{prompt.kind === "truth" ? "VERDADE" : "DESAFIO"} — VOTAÇÃO</div>{prompt.status === "voting" ? <><h3>Uma proposta foi enviada.</h3><p className="muted">O conteúdo fica oculto até a votação terminar.</p><div className="vote-count"><span>👍 {yes} aprova</span><span>👎 {no} recusa</span></div>{eligible.some(p => p.id === socket.id) ? <div className="choice-buttons"><button disabled={voted} onClick={() => socket.emit("prompt:vote", { approve: true })}>APROVAR</button><button disabled={voted} onClick={() => socket.emit("prompt:vote", { approve: false })}>RECUSAR</button></div> : <p className="muted tiny">Você não participa desta votação.</p>}</> : prompt.status === "approved" ? <><h3>{prompt.text}</h3><p>Para: <b>{target?.name}</b></p>{isTarget && <div className="choice-buttons"><button onClick={() => socket.emit("prompt:finish", { completed: true })}>CONCLUÍDO</button><button onClick={() => socket.emit("prompt:finish", { completed: false })}>PASSAR</button></div>}</> : <><h3>Proposta recusada.</h3><p className="muted">O autor pode enviar outra proposta.</p>{isMyTurnToAsk && <button className="primary" onClick={() => { room.prompt = null; setRoom({...room, prompt:null}); }}>TENTAR NOVAMENTE</button>}</>}</div>}
        {room.bottle && !prompt && isMyTurnToAsk && <div className="prompt-entry"><label className="field-label">ESCREVA {kind === "truth" ? "A PERGUNTA" : "O DESAFIO"}</label><textarea className="text-input" rows="3" maxLength="300" placeholder={kind === "truth" ? "Digite uma pergunta..." : "Digite um desafio seguro..."} value={promptText} onChange={e => setPromptText(e.target.value)}/><button className="primary full" onClick={sendPrompt}>ENVIAR PARA VOTAÇÃO</button></div>}
        {error && <p className="error">{error}</p>}
        <div className="mini-players">{room.players.map(p => <div key={p.id} className={(p.id === target?.id ? "is-target " : "") + "mini-player"}><Avatar player={p}/><span>{p.name}</span></div>)}</div>
      </div>
      <aside className="chat-panel"><h3><MessageCircle size={17}/> CHAT DA SALA</h3><div className="messages">{messages.map(m => <div className="message" key={m.id}><b>{m.name}</b><p>{m.text}</p></div>)}<div ref={chatEnd}/></div><form className="chat-form" onSubmit={sendChat}><input value={chatText} onChange={e => setChatText(e.target.value)} placeholder="Escreva uma mensagem..." maxLength="250"/><button>↑</button></form></aside>
    </section>}

    {settingsOpen && <div className="modal-backdrop" onClick={() => setSettingsOpen(false)}><div className="settings-modal" onClick={e => e.stopPropagation()}><button className="close" onClick={() => setSettingsOpen(false)}>×</button><div className="eyebrow">PREFERÊNCIAS</div><h2>Opções</h2><label className="setting-row"><span><Volume2 size={17}/> Efeitos sonoros</span><input type="checkbox" checked={sound} onChange={e => setSound(e.target.checked)}/></label><p className="muted tiny">Mais configurações serão adicionadas nas próximas versões.</p></div></div>}
    <footer className="site-footer"><span>FALA OU ENFRENTA © 2026</span><span>JOGUE COM RESPEITO. TODO MUNDO PODE PASSAR.</span></footer>
  </main>;
}

function Avatar({ player }) {
  return <div className="avatar">{player?.avatar ? <img src={player.avatar} alt=""/> : <span>{initials(player?.name)}</span>}</div>;
}''',
"src/style.css": r'''@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{font-family:Manrope,Arial,sans-serif;color:#f4f2ee;background:#090909;font-synthesis:none}*{box-sizing:border-box}body{margin:0;min-width:320px;background:radial-gradient(ellipse at 50% 20%,#191313 0,#090909 55%)}button,input,textarea{font:inherit}button{cursor:pointer}.app-shell{max-width:1440px;min-height:100vh;margin:auto;padding:0 5.5vw;display:flex;flex-direction:column}.topbar{height:78px;border-bottom:1px solid #292525;display:flex;align-items:center;justify-content:space-between}.brand{display:flex;align-items:center;gap:12px;background:none;border:0;color:#f4f2ee;font-weight:800;letter-spacing:2px;font-size:12px}.brand b{color:#e44b42}.brand-mark{width:30px;height:30px;display:grid;place-items:center;background:#d93e36;color:white;font-size:19px;border-radius:8px}.icon-btn,.top-code button{background:none;color:#aaa;border:0}.top-code{font:11px 'DM Mono';letter-spacing:1px;color:#777;display:flex;align-items:center;gap:10px}.top-code b{color:#f5f1ec;font-size:15px}.hero{position:relative;min-height:690px;padding:105px 0 25px;overflow:hidden}.eyebrow,.field-label{font:11px 'DM Mono',monospace;letter-spacing:2.5px;color:#d64b43}.hero h1{font-size:clamp(58px,9vw,118px);line-height:.88;letter-spacing:-7px;margin:24px 0;font-weight:800;position:relative;z-index:2}.hero h1 em,h2 em{font-style:normal;color:#e34b43}.hero p,.muted{color:#999}.hero>p{max-width:400px;font-size:15px;line-height:1.8;position:relative;z-index:2}.hero-actions{display:flex;gap:12px;margin-top:32px;position:relative;z-index:3}.primary,.secondary{border:0;padding:16px 23px;font-weight:800;font-size:11px;letter-spacing:1.3px;border-radius:4px}.primary{background:#d9433b;color:white;box-shadow:0 8px 30px #d9433b25}.primary:hover{background:#f05249}.primary:disabled{opacity:.35;cursor:not-allowed}.primary span{margin-left:22px}.secondary{background:#1d1b1b;border:1px solid #373131;color:#eee}.hero-bottle{position:absolute;width:46%;right:0;top:180px;opacity:.9;pointer-events:none}.bottle-wrap{position:relative;max-width:620px;margin:15px auto}.bottle-canvas{width:100%;height:240px}.bottle-pointer{position:absolute;top:-2px;left:50%;transform:translateX(-50%);color:#df4b42;font-size:17px}.hero-foot{position:absolute;bottom:25px;left:0;right:0;display:flex;justify-content:space-between;border-top:1px solid #292525;padding-top:18px;color:#686363;font:10px 'DM Mono';letter-spacing:1px}.panel{margin:70px auto 100px;width:100%;max-width:540px;background:#121111;border:1px solid #302a29;padding:38px;border-radius:10px}.narrow h2,.game-main h2,.settings-modal h2{font-size:36px;letter-spacing:-1.5px;margin:14px 0 8px}.back{background:none;border:0;color:#aaa;display:flex;align-items:center;gap:8px;font-size:10px;letter-spacing:1px;margin-bottom:40px}.avatar-upload{margin:28px auto;position:relative;width:100px;height:100px;border-radius:50%;background:#292323;border:1px dashed #6d4440;display:grid;place-items:center;overflow:hidden;color:#eee;font-size:27px;cursor:pointer}.avatar-upload img,.avatar img{width:100%;height:100%;object-fit:cover}.avatar-upload small{position:absolute;bottom:0;background:#d9433b;width:100%;text-align:center;font:9px 'DM Mono';padding:5px}.avatar-upload input{position:absolute;inset:0;opacity:0;cursor:pointer}.field-label{display:block;margin:18px 0 9px}.text-input{width:100%;background:#090909;border:1px solid #373131;border-radius:4px;color:white;padding:14px;outline:none;resize:vertical}.text-input:focus{border-color:#d9433b}.full{width:100%;margin-top:18px}.error{color:#ff8178;font-size:12px}.choice-card{width:100%;display:flex;flex-direction:column;text-align:left;gap:8px;background:#1a1717;border:1px solid #3b3030;color:white;padding:22px;margin:24px 0;border-radius:6px}.choice-card b{font-size:16px}.choice-card span{color:#999;font-size:12px}.join-row{display:flex;gap:9px}.join-row .text-input{min-width:0;text-transform:uppercase}.game-layout{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:26px;padding:55px 0;flex:1}.game-main,.chat-panel{background:#121111;border:1px solid #2c2727;border-radius:8px;padding:30px;min-width:0}.player-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(105px,1fr));gap:15px;margin:35px 0}.player-card{background:#1b1919;border:1px solid #302a2a;border-radius:7px;padding:18px 8px;display:flex;align-items:center;flex-direction:column;gap:8px;font-size:12px}.player-card small{font:9px 'DM Mono';color:#d94b43}.avatar{width:54px;height:54px;border-radius:50%;background:#332b2a;border:2px solid #6a3935;display:grid;place-items:center;overflow:hidden;font-weight:800;color:#e9b1aa}.lobby-footer{border-top:1px solid #302a2a;padding-top:20px;display:flex;justify-content:space-between;align-items:center;gap:15px}.lobby-footer span{display:flex;align-items:center;gap:8px;color:#aaa;font-size:12px}.tiny{font-size:10px}.roundline{display:flex;justify-content:space-between;align-items:center}.live-dot{font:10px 'DM Mono';color:#e46a60}.live-dot:before{content:"";display:inline-block;width:6px;height:6px;border-radius:50%;background:#e44b42;margin-right:7px}.spin-button{display:flex;align-items:center;gap:10px;margin:5px auto 25px}.selected-row{display:flex;align-items:center;justify-content:center;gap:28px;margin:25px 0 5px}.selected-row>div:not(.versus){display:flex;flex-direction:column;align-items:center;gap:7px;font-size:12px}.selected-row small{font:9px 'DM Mono';color:#d64b43;letter-spacing:1px}.versus{color:#666;font-size:22px}.decision,.prompt-card,.prompt-entry{max-width:510px;margin:20px auto;background:#1b1818;border:1px solid #3a2d2c;padding:23px;border-radius:7px;text-align:center}.decision h3,.prompt-card h3{margin:0 0 8px;font-size:20px}.decision p,.prompt-card p{color:#999;font-size:12px}.choice-buttons{display:flex;gap:10px;margin:17px 0}.choice-buttons button{flex:1;background:#292323;color:#eee;border:1px solid #493432;padding:13px 8px;border-radius:4px;font-size:10px;font-weight:800;letter-spacing:1px}.choice-buttons button:hover,.choice-buttons button.selected{border-color:#e04a42;background:#3a211f}.choice-buttons button:disabled{opacity:.35}.prompt-card{text-align:left}.prompt-card .choice-buttons{margin-bottom:0}.vote-count{display:flex;gap:18px;color:#bbb;font-size:12px}.prompt-entry{text-align:left}.mini-players{display:flex;flex-wrap:wrap;justify-content:center;gap:14px;border-top:1px solid #302a2a;padding-top:20px;margin-top:28px}.mini-player{display:flex;align-items:center;gap:6px;color:#888;font-size:10px}.mini-player .avatar{width:28px;height:28px;font-size:9px}.mini-player.is-target{color:#fff}.mini-player.is-target .avatar{border-color:#ed5148}.center{text-align:center}.chat-panel{display:flex;flex-direction:column;max-height:720px}.chat-panel h3{display:flex;align-items:center;gap:8px;font-size:12px;letter-spacing:1px;margin:0 0 20px}.messages{overflow:auto;flex:1;min-height:220px}.message{margin-bottom:14px}.message b{font-size:11px;color:#e16b63}.message p{font-size:12px;color:#ddd;margin:4px 0;overflow-wrap:anywhere}.chat-form{display:flex;gap:6px;border-top:1px solid #302a2a;padding-top:14px}.chat-form input{min-width:0;flex:1;background:#090909;border:1px solid #332e2e;color:white;padding:11px;border-radius:4px;font-size:11px}.chat-form button{width:38px;border:0;background:#d9433b;color:white;border-radius:4px;font-size:20px}.site-footer{display:flex;justify-content:space-between;border-top:1px solid #292525;padding:18px 0;color:#666;font:9px 'DM Mono';letter-spacing:1px}.modal-backdrop{position:fixed;inset:0;background:#000b;display:grid;place-items:center;z-index:20;padding:20px}.settings-modal{position:relative;width:min(100%,420px);background:#171414;border:1px solid #493432;padding:32px;border-radius:8px}.close{position:absolute;right:18px;top:12px;background:none;border:0;color:#aaa;font-size:26px}.setting-row{display:flex;align-items:center;justify-content:space-between;border-top:1px solid #342d2d;padding:18px 0;margin-top:20px}.setting-row span{display:flex;align-items:center;gap:10px;font-size:13px}
@media(max-width:850px){.game-layout{grid-template-columns:1fr}.chat-panel{max-height:380px}.hero-bottle{right:-18%;width:60%;opacity:.35}.hero h1{letter-spacing:-4px}.hero{min-height:640px}.site-footer{gap:15px;flex-wrap:wrap}}
@media(max-width:520px){.app-shell{padding:0 18px}.topbar{height:65px}.brand{font-size:10px;letter-spacing:1px}.hero{padding-top:95px}.hero h1{font-size:65px}.hero-actions{flex-direction:column;max-width:260px}.hero-bottle{top:250px;right:-35%;width:85%;opacity:.25}.hero-foot{font-size:8px;gap:8px}.panel{padding:24px;margin:35px auto 60px}.game-layout{padding:25px 0}.game-main,.chat-panel{padding:18px}.lobby-footer{align-items:flex-start;flex-direction:column}.join-row{flex-direction:column}.selected-row{gap:12px}.selected-row .avatar{width:45px;height:45px}}
'''
}
for path, content in files.items():
    full = os.path.join(root, path)
    os.makedirs(os.path.dirname(full), exist_ok=True)
    with open(full, "w", encoding="utf-8") as f:
        f.write(content)

readme = r'''# Fala ou Enfrenta — versão inicial

## Requisitos
- Node.js 20 ou superior
- npm

## Instalar e executar
1. Extraia o ZIP.
2. Abra a pasta `fala-ou-enfrenta` no VS Code.
3. Abra o terminal nessa pasta.
4. Execute:

```bash
npm install
npm run dev
```

5. Abra `http://localhost:5173`.

O frontend roda na porta 5173 e o servidor multiplayer na porta 3001.

## Testar com amigos na mesma rede
O servidor deve estar acessível pela rede. Configure `VITE_SERVER_URL` com o endereço IP da máquina que está executando o servidor, por exemplo:

```bash
# Windows PowerShell
$env:VITE_SERVER_URL="http://192.168.1.20:3001"
npm run client
```

Para jogar pela internet, publique o frontend e o servidor em serviços compatíveis com WebSocket, configure `VITE_SERVER_URL` para a URL pública do servidor e habilite HTTPS/WSS. Não exponha o servidor local diretamente sem configurar firewall e hospedagem.

## O que esta versão já inclui
- Tela inicial, perfil com apelido e foto.
- Criação e entrada em sala privada por código.
- Até 12 participantes por sala.
- Anfitrião e início de partida.
- Garrafa 3D renderizada com Three.js.
- Seleção sincronizada de quem responde e de quem pergunta.
- Envio de pergunta/desafio e votação por maioria.
- Chat em tempo real.
- Histórico básico mantido em memória enquanto o servidor está ativo.

## Limitações conhecidas desta primeira versão
- Salas e histórico ficam na memória do servidor e são perdidos quando ele reinicia.
- A seleção de verdade/desafio precisa ser confirmada pelo jogador selecionado; melhorias de UX podem ser adicionadas.
- O estado das salas não possui banco de dados, autenticação ou moderação avançada.
- Para produção, configure HTTPS, limites de requisição, validação mais rígida, persistência, moderação e política de privacidade.

## Estrutura
- `src/App.jsx`: telas e lógica do cliente.
- `src/style.css`: visual.
- `server/index.js`: servidor multiplayer Socket.IO.
'''
with open(os.path.join(root, "README.md"), "w", encoding="utf-8") as f:
    f.write(readme)

zip_path = "/mnt/data/fala-ou-enfrenta-codigo.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for base, _, names in os.walk(root):
        for name in names:
            path = os.path.join(base, name)
            z.write(path, os.path.relpath(path, "/mnt/data"))
print(zip_path)
