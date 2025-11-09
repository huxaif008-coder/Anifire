import React, { useState, useEffect, useRef } from 'react';

// Import Firebase (Web SDK - correct for this environment)
import { initializeApp } from 'firebase/app';
import {
  getAuth,
  signInAnonymously,
  signInWithCustomToken,
  onAuthStateChanged,
} from 'firebase/auth';
import {
  getFirestore,
  collection,
  addDoc,
  onSnapshot,
  query,
} from 'firebase/firestore';

// --- Firebase Config and Init ---

// Global variables injected by the environment
const firebaseConfig = typeof __firebase_config !== 'undefined' 
  ? JSON.parse(__firebase_config) 
  : { apiKey: "YOUR_FALLBACK_API_KEY", authDomain: "...", projectId: "..." };

const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

let app;
let auth;
let db;
let leaderboardCollectionRef;

// Initialize Firebase
try {
  app = initializeApp(firebaseConfig);
  auth = getAuth(app);
  db = getFirestore(app);
  // Public collection for the leaderboard
  leaderboardCollectionRef = collection(db, `artifacts/${appId}/public/data/leaderboard`);
} catch (e) {
  console.error("Firebase initialization error:", e);
}

// --- Game Data ---

// Player Character
const PLAYER_CHARACTER = {
  name: 'Kaito',
  // Placeholder image for our anime hero
  image: 'https://placehold.co/150x150/ff6347/ffffff?text=Kaito',
  hp: 100,
  maxHp: 100,
  energy: 30,
  maxEnergy: 100,
  attacks: [
    { name: 'Swift Strike', damage: 15, energyCost: 0 },
    { name: 'Dragon Fist', damage: 40, energyCost: 25 },
  ],
};

// NPC Opponents
const NPCS = [
  {
    name: 'Goblin Rogue',
    image: 'https://placehold.co/150x150/4caf50/ffffff?text=Goblin',
    hp: 50,
    maxHp: 50,
    energy: 20,
    maxEnergy: 100,
    attacks: [
      { name: 'Dagger', damage: 10, energyCost: 0 },
      { name: 'Shadow Slit', damage: 25, energyCost: 20 },
    ],
  },
  {
    name: 'Orc Warrior',
    image: 'https://placehold.co/150x150/795548/ffffff?text=Orc',
    hp: 80,
    maxHp: 80,
    energy: 30,
    maxEnergy: 100,
    attacks: [
      { name: 'Cleave', damage: 15, energyCost: 0 },
      { name: 'War Stomp', damage: 35, energyCost: 30 },
    ],
  },
  {
    name: 'Shadow Demon',
    image: 'https://placehold.co/150x150/212121/ffffff?text=Demon',
    hp: 120,
    maxHp: 120,
    energy: 50,
    maxEnergy: 100,
    attacks: [
      { name: 'Dark Claw', damage: 20, energyCost: 0 },
      { name: 'Void Blast', damage: 50, energyCost: 40 },
    ],
  },
];

// Custom Alert/Modal (since window.alert is disallowed)
const CustomAlert = ({ message, title, onClose }) => {
  if (!message) return null;
  return (
    <div style={modalStyles.backdrop}>
      <div style={modalStyles.modal}>
        <h3 style={modalStyles.title}>{title}</h3>
        <p style={modalStyles.message}>{message}</p>
        <button style={modalStyles.button} onClick={onClose}>
          OK
        </button>
      </div>
    </div>
  );
};

// --- Helper Components ---

// Health/Energy Bar
const StatBar = ({ label, value, maxValue, color }) => (
  <div style={styles.statBarContainer}>
    <span style={styles.statBarLabel}>{`${label}: ${value} / ${maxValue}`}</span>
    <div style={styles.statBarBackground}>
      <div
        style={{
          ...styles.statBarFill,
          width: `${(value / maxValue) * 100}%`,
          backgroundColor: color,
        }}
      />
    </div>
  </div>
);

// Character Display
const CharacterCard = ({ character }) => (
  <div style={styles.characterCard}>
    <h2 style={styles.characterName}>{character.name}</h2>
    <img
      src={character.image}
      alt={character.name}
      style={styles.characterImage}
    />
    <StatBar
      label="HP"
      value={character.hp}
      maxValue={character.maxHp}
      color="#e74c3c"
    />
    <StatBar
      label="Energy"
      value={character.energy}
      maxValue={character.maxEnergy}
      color="#3498db"
    />
  </div>
);

// --- Screens ---

// Home Screen
const HomeScreen = ({ onStartBattle, onViewLeaderboard }) => (
  <div style={styles.container}>
    <h1 style={styles.title}>Anime Battle Royale</h1>
    <p style={styles.subtitle}>Turn-Based Battles</p>
    <button style={styles.button} onClick={onStartBattle}>
      <span style={styles.buttonText}>Start Offline Battle</span>
    </button>
    <button style={styles.button} onClick={onViewLeaderboard}>
      <span style={styles.buttonText}>View Leaderboard</span>
    </button>
  </div>
);

// Game Screen
const GameScreen = ({ onGameOver }) => {
  const [player, setPlayer] = useState({ ...PLAYER_CHARACTER, hp: PLAYER_CHARACTER.maxHp, energy: PLAYER_CHARACTER.maxEnergy });
  const [npc, setNpc] = useState(null);
  const [npcIndex, setNpcIndex] = useState(0);
  const [battleLog, setBattleLog] = useState([]);
  const [isPlayerTurn, setIsPlayerTurn] = useState(true);
  const battleLogRef = useRef();

  // Scroll to bottom of battle log on update
  useEffect(() => {
    if (battleLogRef.current) {
      battleLogRef.current.scrollTop = battleLogRef.current.scrollHeight;
    }
  }, [battleLog]);

  // Load first NPC
  useEffect(() => {
    const firstNpc = { ...NPCS[0], hp: NPCS[0].maxHp, energy: NPCS[0].maxEnergy };
    setNpc(firstNpc);
    logMessage(`A wild ${firstNpc.name} appears!`);
  }, []);

  // Check for battle end
  useEffect(() => {
    if (!npc) return;

    if (player.hp <= 0) {
      logMessage(`${player.name} has been defeated!`);
      setTimeout(() => onGameOver(false, npcIndex), 2000);
    } else if (npc.hp <= 0) {
      logMessage(`${npc.name} has been defeated!`);
      const nextNpcIndex = npcIndex + 1;
      if (nextNpcIndex < NPCS.length) {
        // Next battle
        setTimeout(() => {
          setNpcIndex(nextNpcIndex);
          const nextNpc = { ...NPCS[nextNpcIndex], hp: NPCS[nextNpcIndex].maxHp, energy: NPCS[nextNpcIndex].maxEnergy };
          setNpc(nextNpc);
          setIsPlayerTurn(true);
          logMessage(`The next challenger approaches: ${nextNpc.name}!`);
        }, 2000);
      } else {
        // Player wins the game!
        logMessage('You have defeated all challengers!');
        setTimeout(() => onGameOver(true, nextNpcIndex), 2000);
      }
    }
  }, [player.hp, npc ? npc.hp : null]);

  const logMessage = (message) => {
    setBattleLog((prevLog) => [...prevLog, message].slice(-10)); // Keep last 10 messages
  };

  const handlePlayerAction = (action) => {
    if (!isPlayerTurn || !npc || player.hp <= 0 || npc.hp <= 0) return;
    setIsPlayerTurn(false);
    let playerDamage = 0;
    let newPlayerEnergy = player.energy;

    if (action.name === 'Charge Energy') {
      newPlayerEnergy = Math.min(player.maxEnergy, player.energy + 30);
      logMessage(`${player.name} charges energy!`);
    } else if (action.energyCost > player.energy) {
      logMessage(`${player.name} doesn't have enough energy for ${action.name}!`);
      setIsPlayerTurn(true); // Give turn back
      return;
    } else {
      playerDamage = action.damage + Math.floor(Math.random() * 10); // Add some variance
      newPlayerEnergy -= action.energyCost;
      logMessage(`${player.name} uses ${action.name} for ${playerDamage} damage!`);
    }

    setPlayer({ ...player, energy: newPlayerEnergy });
    setNpc((prevNpc) => ({ ...prevNpc, hp: Math.max(0, prevNpc.hp - playerDamage) }));

    // NPC turn after a delay
    if (npc.hp - playerDamage > 0 && player.hp > 0) {
      setTimeout(handleNpcTurn, 1500);
    }
  };

  const handleNpcTurn = () => {
    if (!npc) return;
    let npcDamage = 0;
    let newNpcEnergy = npc.energy;

    // NPC AI: 50% chance to use special if energy is available
    const canUseSpecial = npc.energy >= npc.attacks[1].energyCost;
    const useSpecial = canUseSpecial && Math.random() > 0.5;

    let attack;
    if (useSpecial) {
      attack = npc.attacks[1];
      newNpcEnergy -= attack.energyCost;
    } else {
      attack = npc.attacks[0];
    }

    npcDamage = attack.damage + Math.floor(Math.random() * 5);
    logMessage(`${npc.name} uses ${attack.name} for ${npcDamage} damage!`);

    setNpc((prevNpc) => ({ ...prevNpc, energy: newNpcEnergy }));
    setPlayer((prevPlayer) => ({
      ...prevPlayer,
      hp: Math.max(0, prevPlayer.hp - npcDamage),
    }));
    setIsPlayerTurn(true);
  };

  if (!npc) {
    return <div style={styles.container}><span style={styles.loadingText}>Loading battle...</span></div>;
  }

  return (
    <div style={styles.gameContainer}>
      {/* Opponent */}
      <CharacterCard character={npc} />

      {/* Battle Log */}
      <div style={styles.battleLogContainer} ref={battleLogRef}>
        {battleLog.map((msg, index) => (
          <p key={index} style={styles.battleLogText}>
            {msg}
          </p>
        ))}
      </div>

      {/* Player */}
      <CharacterCard character={player} />

      {/* Action Buttons */}
      <div style={styles.actionContainer}>
        {player.attacks.map((attack) => (
          <button
            key={attack.name}
            style={{
              ...styles.actionButton,
              ...(!isPlayerTurn && styles.buttonDisabled),
            }}
            onClick={() => handlePlayerAction(attack)}
            disabled={!isPlayerTurn}
          >
            <span style={styles.buttonText}>{`${attack.name} (${attack.energyCost} E)`}</span>
          </button>
        ))}
        <button
          style={{
            ...styles.actionButton,
            ...(!isPlayerTurn && styles.buttonDisabled),
          }}
          onClick={() => handlePlayerAction({ name: 'Charge Energy' })}
          disabled={!isPlayerTurn}
        >
          <span style={styles.buttonText}>Charge Energy</span>
        </button>
        <button
          style={{
            ...styles.actionButton,
            ...styles.fleeButton,
            ...(!isPlayerTurn && styles.buttonDisabled),
          }}
          onClick={() => onGameOver(false, npcIndex)}
          disabled={!isPlayerTurn}
        >
          <span style={styles.buttonText}>Flee</span>
        </button>
      </div>
    </div>
  );
};

// Leaderboard Screen
const LeaderboardScreen = ({ onBack, userId }) => {
  const [leaderboard, setLeaderboard] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (!db) {
      console.log("Firestore not initialized");
      setLoading(false);
      return;
    }

    // Use onSnapshot for real-time updates
    const q = query(leaderboardCollectionRef);
    const unsubscribe = onSnapshot(q, (querySnapshot) => {
      const scores = [];
      querySnapshot.forEach((doc) => {
        scores.push({ id: doc.id, ...doc.data() });
      });

      // Sort in-memory (descending)
      scores.sort((a, b) => b.score - a.score);

      setLeaderboard(scores.slice(0, 20)); // Show top 20
      setLoading(false);
    }, (error) => {
      console.error("Error fetching leaderboard:", error);
      setLoading(false);
    });

    // Cleanup listener on unmount
    return () => unsubscribe();
  }, [db]);

  return (
    <div style={styles.container}>
      <h1 style={styles.title}>Global Leaderboard</h1>
      <p style={styles.smallText}>Your User ID: {userId || 'Not Logged In'}</p>
      {loading ? (
        <span style={styles.loadingText}>Loading scores...</span>
      ) : (
        <div style={styles.leaderboardList}>
          {leaderboard.map((entry, index) => (
            <div key={entry.id} style={styles.leaderboardEntry}>
              <span style={styles.leaderboardRank}>{`${index + 1}.`}</span>
              <span style={styles.leaderboardName}>{entry.name}</span>
              <span style={styles.leaderboardScore}>{entry.score}</span>
            </div>
          ))}
        </div>
      )}
      <button style={styles.button} onClick={onBack}>
        <span style={styles.buttonText}>Back to Home</span>
      </button>
    </div>
  );
};

// Game Over Screen
const GameOverScreen = ({ onBack, didWin, score }) => {
  const [name, setName] = useState('');
  const [submitted, setSubmitted] = useState(false);
  const [alertMessage, setAlertMessage] = useState(null);

  const handleSubmitScore = async () => {
    if (!name || submitted || !db) return;
    setSubmitted(true);
    try {
      await addDoc(leaderboardCollectionRef, {
        name: name,
        score: score,
        timestamp: new Date(),
      });
      setAlertMessage({ title: 'Score Submitted!', message: 'Your rank has been recorded.' });
    } catch (e) {
      console.error('Error adding document: ', e);
      setAlertMessage({ title: 'Error', message: 'Could not submit score.' });
      setSubmitted(false);
    }
  };

  return (
    <div style={styles.container}>
      <CustomAlert 
        title={alertMessage?.title} 
        message={alertMessage?.message} 
        onClose={() => setAlertMessage(null)} 
      />
      <h1 style={styles.title}>{didWin ? 'Victory!' : 'Game Over'}</h1>
      <p style={styles.subtitle}>
        {didWin
          ? `You defeated all ${score} opponents!`
          : `You were defeated after beating ${score} opponent(s).`}
      </p>

      {didWin && (
        <div style={styles.submitContainer}>
          <p style={styles.label}>Enter your name for the leaderboard:</p>
          <input
            style={styles.input}
            placeholder="Your Warrior Name"
            value={name}
            onChange={(e) => setName(e.target.value)}
            disabled={submitted}
          />
          <button
            style={{
              ...styles.button,
              ...(submitted && styles.buttonDisabled),
            }}
            onClick={handleSubmitScore}
            disabled={submitted}
          >
            <span style={styles.buttonText}>
              {submitted ? 'Submitted!' : 'Submit Score'}
            </span>
          </button>
        </div>
      )}

      <button style={styles.button} onClick={onBack}>
        <span style={styles.buttonText}>Back to Home</span>
      </button>
    </div>
  );
};

// --- Main App Component ---

export default function App() {
  const [screen, setScreen] = useState('home'); // 'home', 'battle', 'leaderboard', 'gameover'
  const [gameResult, setGameResult] = useState({ didWin: false, score: 0 });
  const [userId, setUserId] = useState(null);
  const [isAuthReady, setIsAuthReady] = useState(false);

  // Handle Firebase Auth
  useEffect(() => {
    if (!auth) {
      console.log("Firebase Auth not initialized");
      return;
    }

    const signIn = async () => {
      try {
        // Use setLogLevel('Debug') for Firebase logging (optional)
        // setLogLevel('Debug'); 
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error("Authentication error:", error);
      }
    };

    const unsub = onAuthStateChanged(auth, (user) => {
      if (user) {
        setUserId(user.uid);
      } else {
        setUserId(null);
      }
      setIsAuthReady(true);
    });

    signIn();
    return () => unsub(); // Cleanup listener
  }, [auth]);

  const handleGameOver = (didWin, score) => {
    setGameResult({ didWin, score: didWin ? score : score + 1 }); // Score is number of enemies defeated (index 0 is 1st enemy)
    setScreen('gameover');
  };

  const renderScreen = () => {
    if (!isAuthReady) {
      return (
        <div style={styles.container}>
          <span style={styles.loadingText}>Connecting to server...</span>
        </div>
      );
    }

    switch (screen) {
      case 'battle':
        return <GameScreen onGameOver={handleGameOver} />;
      case 'leaderboard':
        return <LeaderboardScreen onBack={() => setScreen('home')} userId={userId} />;
      case 'gameover':
        return (
          <GameOverScreen
            onBack={() => setScreen('home')}
            didWin={gameResult.didWin}
            score={gameResult.score}
          />
        );
      case 'home':
      default:
        return (
          <HomeScreen
            onStartBattle={() => setScreen('battle')}
            onViewLeaderboard={() => setScreen('leaderboard')}
          />
        );
    }
  };

  return <div style={styles.safeArea}>{renderScreen()}</div>;
}

// --- Styles (Converted from React Native StyleSheet to JS Objects) ---

const styles = {
  safeArea: {
    minHeight: '100vh',
    backgroundColor: '#1a1a2e',
    fontFamily: 'sans-serif',
  },
  container: {
    display: 'flex',
    flexDirection: 'column',
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    padding: '20px',
    minHeight: '100vh',
  },
  gameContainer: {
    display: 'flex',
    flexDirection: 'column',
    justifyContent: 'space-between',
    padding: '10px',
    minHeight: '100vh',
    width: '100%',
    maxWidth: '500px', // Center content on large screens
    margin: '0 auto',
  },
  title: {
    fontSize: '32px',
    fontWeight: 'bold',
    color: '#e0e0e0',
    marginBottom: '10px',
    textAlign: 'center',
  },
  subtitle: {
    fontSize: '18px',
    color: '#b0b0c0',
    marginBottom: '40px',
    textAlign: 'center',
  },
  loadingText: {
    fontSize: '18px',
    color: '#e0e0e0',
  },
  smallText: {
    fontSize: '12px',
    color: '#aaa',
    marginBottom: '10px',
  },
  button: {
    backgroundColor: '#ff6347',
    padding: '15px 30px',
    borderRadius: '10px',
    marginBottom: '15px',
    width: '80%',
    cursor: 'pointer',
    border: 'none',
    boxShadow: '0 4px 6px rgba(0, 0, 0, 0.1)',
    transition: 'background-color 0.2s',
  },
  buttonText: {
    color: '#ffffff',
    fontSize: '18px',
    fontWeight: 'bold',
  },
  buttonDisabled: {
    backgroundColor: '#888',
    cursor: 'not-allowed',
  },
  // Character Card
  characterCard: {
    backgroundColor: '#2a2a4e',
    borderRadius: '10px',
    padding: '15px',
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
    border: '1px solid #4a4a6e',
    marginBottom: '15px',
  },
  characterName: {
    fontSize: '22px',
    fontWeight: 'bold',
    color: '#e0e0e0',
    marginBottom: '10px',
  },
  characterImage: {
    width: '100px',
    height: '100px',
    borderRadius: '50%',
    border: '2px solid #ff6347',
    marginBottom: '10px',
    objectFit: 'cover',
  },
  statBarContainer: {
    width: '100%',
    marginBottom: '5px',
  },
  statBarLabel: {
    color: '#e0e0e0',
    fontSize: '14px',
    marginBottom: '3px',
    display: 'block',
  },
  statBarBackground: {
    height: '20px',
    width: '100%',
    backgroundColor: '#1a1a2e',
    borderRadius: '10px',
    border: '1px solid #4a4a6e',
    overflow: 'hidden',
  },
  statBarFill: {
    height: '100%',
    borderRadius: '10px',
    transition: 'width 0.5s ease-out',
  },
  // Battle Log
  battleLogContainer: {
    height: '150px',
    backgroundColor: '#2a2a4e',
    borderRadius: '10px',
    border: '1px solid #4a4a6e',
    padding: '10px',
    marginVertical: '10px',
    overflowY: 'scroll', // Replaces ScrollView functionality
  },
  battleLogText: {
    color: '#e0e0e0',
    fontSize: '14px',
    fontStyle: 'italic',
    marginBottom: '5px',
  },
  // Action Buttons
  actionContainer: {
    display: 'flex',
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'space-around',
    padding: '10px 0',
  },
  actionButton: {
    backgroundColor: '#3498db',
    padding: '12px',
    borderRadius: '8px',
    width: '48%',
    alignItems: 'center',
    marginBottom: '10px',
    cursor: 'pointer',
    border: 'none',
    boxShadow: '0 2px 4px rgba(0, 0, 0, 0.1)',
  },
  fleeButton: {
    backgroundColor: '#e74c3c',
  },
  // Leaderboard
  leaderboardList: {
    width: '100%',
    maxHeight: '400px',
    overflowY: 'auto',
    padding: '10px',
    marginBottom: '20px',
  },
  leaderboardEntry: {
    display: 'flex',
    flexDirection: 'row',
    justifyContent: 'space-between',
    padding: '15px',
    backgroundColor: '#2a2a4e',
    borderRadius: '8px',
    marginBottom: '10px',
    alignItems: 'center',
  },
  leaderboardRank: {
    fontSize: '18px',
    color: '#ff6347',
    fontWeight: 'bold',
  },
  leaderboardName: {
    fontSize: '18px',
    color: '#e0e0e0',
    flex: 1,
    margin: '0 10px',
    overflow: 'hidden',
    whiteSpace: 'nowrap',
    textOverflow: 'ellipsis',
  },
  leaderboardScore: {
    fontSize: '18px',
    color: '#3498db',
    fontWeight: 'bold',
  },
  // Game Over
  submitContainer: {
    width: '100%',
    alignItems: 'center',
    marginVertical: '20px',
  },
  label: {
    fontSize: '16px',
    color: '#b0b0c0',
    marginBottom: '10px',
  },
  input: {
    width: '90%',
    height: '50px',
    backgroundColor: '#2a2a4e',
    borderRadius: '10px',
    border: '1px solid #4a4a6e',
    color: '#e0e0e0',
    paddingHorizontal: '15px',
    fontSize: '16px',
    marginBottom: '20px',
  },
};

// --- Custom Modal Styles ---
const modalStyles = {
  backdrop: {
    position: 'fixed',
    top: 0,
    left: 0,
    right: 0,
    bottom: 0,
    backgroundColor: 'rgba(0, 0, 0, 0.7)',
    display: 'flex',
    justifyContent: 'center',
    alignItems: 'center',
    zIndex: 1000,
  },
  modal: {
    backgroundColor: '#2a2a4e',
    borderRadius: '15px',
    padding: '30px',
    width: '90%',
    maxWidth: '350px',
    textAlign: 'center',
    boxShadow: '0 5px 15px rgba(0, 0, 0, 0.5)',
  },
  title: {
    color: '#ff6347',
    fontSize: '24px',
    marginBottom: '15px',
  },
  message: {
    color: '#e0e0e0',
    fontSize: '16px',
    marginBottom: '20px',
  },
  button: {
    backgroundColor: '#3498db',
    color: 'white',
    padding: '10px 20px',
    borderRadius: '8px',
    border: 'none',
    cursor: 'pointer',
    fontSize: '16px',
  },
};
