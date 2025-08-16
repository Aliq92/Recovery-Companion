import React, { useEffect, useMemo, useRef, useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import {
  Heart,
  Flame,
  Brain,
  Wind,
  PhoneCall,
  Clock,
  Pause,
  Play,
  RotateCw,
  ShieldCheck,
  Target,
  BookOpen,
  TrendingUp,
  Download,
  Upload,
  Lock,
  Eye,
  EyeOff,
  Calendar,
  Save,
  AlertTriangle,
  X,
} from "lucide-react";
import {
  LineChart,
  Line,
  XAxis,
  YAxis,
  Tooltip,
  ResponsiveContainer,
  ReferenceLine,
} from "recharts";

// ------------------------------------------------------------
// Recovery Companion – single-file React app
// ------------------------------------------------------------
// Design goals
// - Quick daily check-in (mood, urge, triggers)
// - Urge surfing timer + breathing guide
// - SOS / Safety plan & contacts
// - Reasons to recover (editable), affirmations
// - Journaling & CBT thought record
// - Streaks, trends, and gentle progress view
// - Private-by-default mode, localStorage only, export/import
// ------------------------------------------------------------

// ---------- Utilities ----------
const LS_KEY = "recovery_companion_v1";

function load() {
  try {
    const raw = localStorage.getItem(LS_KEY);
    return raw ? JSON.parse(raw) : null;
  } catch (e) {
    return null;
  }
}

function save(data) {
  localStorage.setItem(LS_KEY, JSON.stringify(data));
}

function todayISO() {
  const d = new Date();
  return d.toISOString().slice(0, 10);
}

function daysBetween(aISO, bISO) {
  const a = new Date(aISO);
  const b = new Date(bISO);
  return Math.floor((b.getTime() - a.getTime()) / (1000 * 60 * 60 * 24));
}

function classNames(...xs) {
  return xs.filter(Boolean).join(" ");
}

// ---------- Default state ----------
const defaultState = {
  sobrietyStart: todayISO(),
  privacy: true,
  safeWord: "Lastika",
  profile: {
    name: "",
  },
  contacts: [
    // Example contacts; edit in Settings
    { id: crypto.randomUUID(), label: "Partner", name: "—", phone: "", notes: "Ground me, speak softly" },
    { id: crypto.randomUUID(), label: "Sponsor / Friend", name: "—", phone: "", notes: "Talk me through urges" },
    { id: crypto.randomUUID(), label: "Emergency", name: "—", phone: "", notes: "If I'm in danger" },
  ],
  reasons: [
    "I want peace in my mind and body.",
    "I choose my family and my future over cravings.",
    "The relief is temporary; my freedom is forever.",
  ],
  affirmations: [
    "One urge at a time. One hour at a time.",
    "I can surf this wave without acting on it.",
    "My past is information, not a sentence.",
    "I am building strength in this moment.",
  ],
  routines: {
    morning: [
      { id: crypto.randomUUID(), text: "Glass of water + light stretch", doneDates: [] },
      { id: crypto.randomUUID(), text: "2 min breathing or prayer", doneDates: [] },
    ],
    evening: [
      { id: crypto.randomUUID(), text: "Write one honest sentence", doneDates: [] },
      { id: crypto.randomUUID(), text: "Plan tomorrow's first task", doneDates: [] },
    ],
  },
  checkins: [], // {date, mood:1-5, urge:0-10, triggers:[..], note}
  cravings: [], // {date, urge:0-10, lastedMin:number, coped:boolean}
  journals: [], // {id,date,title,body,tags:[]}
  cbtNotes: [], // {id,date,situation,thoughts,emotion,altThought,action}
};

// ---------- Small UI atoms ----------
function Pill({ children, className = "" }) {
  return (
    <span
      className={classNames(
        "inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-medium",
        "bg-zinc-100 dark:bg-zinc-800 text-zinc-900 dark:text-zinc-100",
        className
      )}
    >
      {children}
    </span>
  );
}

function Section({ title, icon, right, children }) {
  const Icon = icon;
  return (
    <div className="rounded-2xl bg-white/70 dark:bg-zinc-900/60 backdrop-blur shadow-sm ring-1 ring-zinc-200/60 dark:ring-zinc-800 p-5">
      <div className="flex items-center justify-between mb-3">
        <div className="flex items-center gap-2">
          {Icon && <Icon className="w-5 h-5" />}
          <h3 className="text-lg font-semibold">{title}</h3>
        </div>
        {right}
      </div>
      {children}
    </div>
  );
}

function Label({ children }) {
  return <label className="block text-sm font-medium text-zinc-700 dark:text-zinc-300 mb-1">{children}</label>;
}

function TextInput(props) {
  return (
    <input
      {...props}
      className={classNames(
        "w-full rounded-xl border px-3 py-2 text-sm",
        "border-zinc-200 dark:border-zinc-700 bg-white/60 dark:bg-zinc-900/60",
        props.className
      )}
    />
  );
}

function TextArea(props) {
  return (
    <textarea
      {...props}
      className={classNames(
        "w-full rounded-xl border px-3 py-2 text-sm min-h-[120px]",
        "border-zinc-200 dark:border-zinc-700 bg-white/60 dark:bg-zinc-900/60",
        props.className
      )}
    />
  );
}

function PrimaryButton({ children, className = "", ...rest }) {
  return (
    <button
      {...rest}
      className={classNames(
        "inline-flex items-center gap-2 rounded-xl px-4 py-2 text-sm font-semibold",
        "bg-zinc-900 text-white hover:bg-zinc-800 active:bg-zinc-700 dark:bg-zinc-100 dark:text-zinc-900 dark:hover:bg-white",
        "shadow-sm",
        className
      )}
    >
      {children}
    </button>
  );
}

function GhostButton({ children, className = "", ...rest }) {
  return (
    <button
      {...rest}
      className={classNames(
        "inline-flex items-center gap-2 rounded-xl px-3 py-2 text-sm",
        "hover:bg-zinc-100 dark:hover:bg-zinc-800",
        className
      )}
    >
      {children}
    </button>
  );
}

function DangerButton({ children, className = "", ...rest }) {
  return (
    <button
      {...rest}
      className={classNames(
        "inline-flex items-center gap-2 rounded-xl px-4 py-2 text-sm font-semibold",
        "bg-red-600 text-white hover:bg-red-500 active:bg-red-700",
        className
      )}
    >
      {children}
    </button>
  );
}

// ---------- Main component ----------
export default function RecoveryCompanion() {
  const [state, setState] = useState(() => load() || defaultState);
  const [tab, setTab] = useState("today");
  const [search, setSearch] = useState("");
  const [timerSec, setTimerSec] = useState(300); // 5 min urge surf default
  const [timerRunning, setTimerRunning] = useState(false);
  const [privacyMask, setPrivacyMask] = useState(state.privacy);
  const intervalRef = useRef(null);

  // Persist
  useEffect(() => save(state), [state]);

  // Timer
  useEffect(() => {
    if (!timerRunning) return;
    intervalRef.current = setInterval(() => {
      setTimerSec((s) => {
        if (s <= 1) {
          clearInterval(intervalRef.current);
          return 0;
        }
        return s - 1;
      });
    }, 1000);
    return () => clearInterval(intervalRef.current);
  }, [timerRunning]);

  const sobrietyDays = useMemo(() => {
    try {
      return Math.max(0, daysBetween(state.sobrietyStart, todayISO()) + 1);
    } catch {
      return 0;
    }
  }, [state.sobrietyStart]);

  const todayCheckin = state.checkins.find((c) => c.date === todayISO());

  // Derived trend data (last 14 days)
  const trendData = useMemo(() => {
    const arr = [];
    for (let i = 13; i >= 0; i--) {
      const d = new Date();
      d.setDate(d.getDate() - i);
      const iso = d.toISOString().slice(0, 10);
      const cIn = state.checkins.find((c) => c.date === iso);
      arr.push({
        date: iso.slice(5),
        urge: cIn?.urge ?? 0,
        mood: cIn?.mood ?? 0,
      });
    }
    return arr;
  }, [state.checkins]);

  const affirmToday = useMemo(() => {
    const idx = Math.abs((new Date().getFullYear() + new Date().getDate())) % state.affirmations.length;
    return state.affirmations[idx] || "I'm stronger than this moment.";
  }, [state.affirmations]);

  function addCheckin({ mood, urge, triggers, note }) {
    const entry = { date: todayISO(), mood, urge, triggers, note };
    setState((s) => {
      const others = s.checkins.filter((c) => c.date !== entry.date);
      return { ...s, checkins: [...others, entry] };
    });
  }

  function logCraving({ urge, lastedMin, coped }) {
    const entry = { date: todayISO(), urge, lastedMin, coped };
    setState((s) => ({ ...s, cravings: [...s.cravings, entry] }));
  }

  function addJournal({ title, body, tags }) {
    const entry = { id: crypto.randomUUID(), date: todayISO(), title, body, tags };
    setState((s) => ({ ...s, journals: [entry, ...s.journals] }));
  }

  function addCBT({ situation, thoughts, emotion, altThought, action }) {
    const entry = { id: crypto.randomUUID(), date: todayISO(), situation, thoughts, emotion, altThought, action };
    setState((s) => ({ ...s, cbtNotes: [entry, ...s.cbtNotes] }));
  }

  function exportData() {
    const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `recovery-companion-${todayISO()}.json`;
    a.click();
    URL.revokeObjectURL(url);
  }

  function importData(file) {
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const data = JSON.parse(reader.result);
        setState(data);
      } catch (e) {
        alert("Invalid file");
      }
    };
    reader.readAsText(file);
  }

  function masked(text) {
    if (!privacyMask) return text;
    if (!text) return "";
    const len = Math.min(12, Math.max(4, Math.floor(text.length * 0.6)));
    return "•".repeat(len);
  }

  function telHref(num) {
    return num ? `tel:${num.replace(/\s+/g, "")}` : undefined;
  }

  // UI blocks
  function Header() {
    return (
      <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
        <div className="flex items-center gap-3">
          <motion.div initial={{ scale: 0.9 }} animate={{ scale: 1 }} className="p-2 rounded-2xl bg-gradient-to-br from-zinc-900 to-zinc-700 text-white">
            <ShieldCheck className="w-6 h-6" />
          </motion.div>
          <div>
            <h1 className="text-2xl md:text-3xl font-bold tracking-tight">Recovery Companion</h1>
            <p className="text-sm text-zinc-600 dark:text-zinc-400">One urge at a time. One day at a time.</p>
          </div>
        </div>
        <div className="flex items-center gap-2">
          <GhostButton onClick={() => setPrivacyMask((p) => !p)}>
            {privacyMask ? <><Eye className="w-4 h-4" /> Show</> : <><EyeOff className="w-4 h-4" /> Hide</>}
          </GhostButton>
          <PrimaryButton onClick={exportData}><Download className="w-4 h-4" /> Export</PrimaryButton>
          <label className="relative inline-flex items-center cursor-pointer">
            <input type="file" className="sr-only" onChange={(e) => e.target.files?.[0] && importData(e.target.files[0])} />
            <span className="inline-flex items-center gap-2 rounded-xl px-4 py-2 text-sm font-semibold bg-zinc-100 hover:bg-zinc-200 dark:bg-zinc-800 dark:hover:bg-zinc-700">
              <Upload className="w-4 h-4" /> Import
            </span>
          </label>
        </div>
      </div>
    );
  }

  function StatsBar() {
    return (
      <div className="grid grid-cols-2 md:grid-cols-4 gap-3">
        <div className="rounded-2xl p-4 bg-gradient-to-br from-green-600 to-emerald-600 text-white shadow-sm">
          <div className="text-xs/5 opacity-90">Sobriety</div>
          <div className="text-2xl font-bold">{sobrietyDays} days</div>
        </div>
        <div className="rounded-2xl p-4 bg-gradient-to-br from-zinc-900 to-zinc-700 text-white shadow-sm">
          <div className="text-xs/5 opacity-90">Today’s Mood</div>
          <div className="text-2xl font-bold">{todayCheckin?.mood ?? 0}/5</div>
        </div>
        <div className="rounded-2xl p-4 bg-gradient-to-br from-orange-600 to-red-600 text-white shadow-sm">
          <div className="text-xs/5 opacity-90">Urge Level</div>
          <div className="text-2xl font-bold">{todayCheckin?.urge ?? 0}/10</div>
        </div>
        <div className="rounded-2xl p-4 bg-gradient-to-br from-cyan-600 to-blue-600 text-white shadow-sm">
          <div className="text-xs/5 opacity-90">Entries</div>
          <div className="text-2xl font-bold">{state.journals.length}</div>
        </div>
      </div>
    );
  }

  function CheckInCard() {
    const [mood, setMood] = useState(todayCheckin?.mood ?? 3);
    const [urge, setUrge] = useState(todayCheckin?.urge ?? 4);
    const [triggers, setTriggers] = useState(todayCheckin?.triggers?.join(", ") ?? "");
    const [note, setNote] = useState(todayCheckin?.note ?? "");

    return (
      <Section title="Daily Check‑In" icon={Heart} right={<Pill>~2 min</Pill>}>
        <div className="grid md:grid-cols-2 gap-4">
          <div>
            <Label>Mood (1–5)</Label>
            <input type="range" min={1} max={5} value={mood} onChange={(e) => setMood(Number(e.target.value))} className="w-full" />
            <div className="text-sm text-zinc-600 mt-1">{mood} / 5</div>
          </div>
          <div>
            <Label>Urge (0–10)</Label>
            <input type="range" min={0} max={10} value={urge} onChange={(e) => setUrge(Number(e.target.value))} className="w-full" />
            <div className="text-sm text-zinc-600 mt-1">{urge} / 10</div>
          </div>
        </div>
        <div className="grid md:grid-cols-2 gap-4 mt-4">
          <div>
            <Label>Triggers noticed</Label>
            <TextInput placeholder="e.g., payday, stress, being alone" value={triggers} onChange={(e) => setTriggers(e.target.value)} />
          </div>
          <div>
            <Label>Note (optional)</Label>
            <TextInput placeholder="Anything you want to remember about today" value={note} onChange={(e) => setNote(e.target.value)} />
          </div>
        </div>
        <div className="mt-4 flex gap-2">
          <PrimaryButton onClick={() => addCheckin({ mood, urge, triggers: triggers.split(",").map((t) => t.trim()).filter(Boolean), note })}>
            <Save className="w-4 h-4" /> Save check‑in
          </PrimaryButton>
          <GhostButton onClick={() => { setMood(3); setUrge(4); setTriggers(""); setNote(""); }}>
            <RotateCw className="w-4 h-4" /> Reset
          </GhostButton>
        </div>
      </Section>
    );
  }

  function UrgeTimerCard() {
    const mm = String(Math.floor(timerSec / 60)).padStart(2, "0");
    const ss = String(timerSec % 60).padStart(2, "0");

    return (
      <Section title="Urge Surfing Timer" icon={Flame} right={<Pill>Ride the wave</Pill>}>
        <div className="flex flex-col md:flex-row items-center gap-6">
          <div className="flex-1">
            <div className="text-5xl font-bold tracking-tight">{mm}:{ss}</div>
            <div className="mt-3 flex flex-wrap gap-2">
              <PrimaryButton onClick={() => setTimerRunning(true)} disabled={timerRunning}><Play className="w-4 h-4" /> Start</PrimaryButton>
              <GhostButton onClick={() => setTimerRunning(false)} disabled={!timerRunning}><Pause className="w-4 h-4" /> Pause</GhostButton>
              <GhostButton onClick={() => { setTimerRunning(false); setTimerSec(300); }}><RotateCw className="w-4 h-4" /> Reset 5:00</GhostButton>
              <GhostButton onClick={() => { setTimerRunning(false); setTimerSec(600); }}><Clock className="w-4 h-4" /> 10:00</GhostButton>
            </div>
          </div>
          <div className="flex-1">
            <div className="rounded-xl border border-zinc-200 dark:border-zinc-800 p-4 text-sm leading-relaxed">
              <p className="font-semibold mb-2">How to surf an urge</p>
              <ol className="list-decimal pl-5 space-y-1">
                <li>Notice the craving. Name it: <em>“This is an urge.”</em></li>
                <li>Rate it 0–10. Breathe slowly through the peak.</li>
                <li>Focus on the body sensations; let them rise and fall like a wave.</li>
                <li>Remind yourself it will pass even if you do nothing.</li>
                <li>After the timer, record how you coped; celebrate any win.</li>
              </ol>
            </div>
          </div>
        </div>
      </Section>
    );
  }

  function BreathingCard() {
    const [phase, setPhase] = useState("inhale");
    const [count, setCount] = useState(4);
    const [running, setRunning] = useState(false);
    const seq = [
      { name: "Inhale", secs: 4 },
      { name: "Hold", secs: 7 },
      { name: "Exhale", secs: 8 },
    ];

    useEffect(() => {
      if (!running) return;
      let step = 0;
      setPhase(seq[0].name);
      setCount(seq[0].secs);
      const id = setInterval(() => {
        setCount((c) => {
          if (c > 1) return c - 1;
          step = (step + 1) % seq.length;
          setPhase(seq[step].name);
          return seq[step].secs;
        });
      }, 1000);
      return () => clearInterval(id);
    }, [running]);

    return (
      <Section title="4-7-8 Breathing" icon={Wind} right={<Pill>~1 min</Pill>}>
        <div className="flex flex-col md:flex-row items-center gap-6">
          <div className="flex-1 flex flex-col items-center">
            <motion.div
              animate={{ scale: phase === "Inhale" ? 1.1 : phase === "Hold" ? 1 : 0.9 }}
              transition={{ type: "spring", stiffness: 120, damping: 12 }}
              className="w-40 h-40 rounded-full bg-gradient-to-br from-cyan-500 to-blue-600 shadow-inner flex items-center justify-center text-white text-4xl font-bold"
            >
              {count}
            </motion.div>
            <div className="mt-3 text-sm text-zinc-600 dark:text-zinc-400">{phase}</div>
            <div className="mt-3 flex gap-2">
              <PrimaryButton onClick={() => setRunning(true)} disabled={running}><Play className="w-4 h-4" /> Start</PrimaryButton>
              <GhostButton onClick={() => setRunning(false)} disabled={!running}><Pause className="w-4 h-4" /> Pause</GhostButton>
            </div>
          </div>
          <div className="flex-1 text-sm leading-relaxed">
            <p className="font-semibold mb-2">Why it helps</p>
            <p>Slow breathing lowers adrenaline and calms the nervous system. Try 4 rounds: inhale 4 s, hold 7 s, exhale 8 s.</p>
          </div>
        </div>
      </Section>
    );
  }

  function SOSCard() {
    return (
      <Section title="SOS & Safety Plan" icon={PhoneCall} right={<Pill>Use early</Pill>}>
        <div className="grid md:grid-cols-2 gap-4">
          <div className="space-y-3">
            {state.contacts.map((c) => (
              <div key={c.id} className="flex items-center justify-between rounded-xl border border-zinc-200 dark:border-zinc-800 p-3">
                <div>
                  <div className="text-sm font-semibold">{c.label}{c.name ? ` — ${privacyMask ? masked(c.name) : c.name}` : ""}</div>
                  <div className="text-xs text-zinc-600 dark:text-zinc-400">{privacyMask ? masked(c.notes) : c.notes}</div>
                </div>
                <div className="flex items-center gap-2">
                  <a href={telHref(c.phone)} className={classNames("inline-flex items-center gap-2 rounded-xl px-3 py-2 text-sm",
                    "bg-emerald-600 text-white hover:bg-emerald-500 disabled:opacity-50",
                  )} onClick={(e) => !c.phone && e.preventDefault()}>
                    <PhoneCall className="w-4 h-4" /> Call
                  </a>
                </div>
              </div>
            ))}
          </div>
          <div className="text-sm leading-relaxed">
            <p className="font-semibold mb-2">My safety plan</p>
            <ol className="list-decimal pl-5 space-y-1">
              <li>Say safe word “{state.safeWord}” and move to a public/bright area.</li>
              <li>Text/call a contact above. Share where I am and what I’m feeling.</li>
              <li>Start a 10‑minute urge timer and do 4‑7‑8 breathing.</li>
              <li>Change location; drink water; eat something small.</li>
              <li>Review “Reasons to Recover” and do a 2‑sentence journal.</li>
            </ol>
            <div className="mt-3 text-xs text-zinc-500">Customize contacts & plan in Settings.</div>
          </div>
        </div>
      </Section>
    );
  }

  function ReasonsCard() {
    const [newReason, setNewReason] = useState("");
    return (
      <Section title="Reasons to Recover" icon={Target} right={<Pill>Read when urges hit</Pill>}>
        <div className="space-y-2">
          {state.reasons.map((r, i) => (
            <div key={i} className="rounded-xl border border-zinc-200 dark:border-zinc-800 p-3 flex items-start justify-between gap-3">
              <div className="text-sm">{privacyMask ? masked(r) : r}</div>
              <GhostButton onClick={() => setState((s) => ({ ...s, reasons: s.reasons.filter((_, j) => j !== i) }))}><X className="w-4 h-4" /></GhostButton>
            </div>
          ))}
          <div className="flex gap-2 mt-3">
            <TextInput placeholder="Add a powerful reason" value={newReason} onChange={(e) => setNewReason(e.target.value)} />
            <PrimaryButton onClick={() => { if (!newReason.trim()) return; setState((s) => ({ ...s, reasons: [...s.reasons, newReason.trim()] })); setNewReason(""); }}>Add</PrimaryButton>
          </div>
        </div>
      </Section>
    );
  }

  function JournalsCard() {
    const [title, setTitle] = useState("");
    const [body, setBody] = useState("");
    const [tags, setTags] = useState("");

    const list = state.journals.filter(
      (j) => !search || j.title.toLowerCase().includes(search.toLowerCase()) || j.body.toLowerCase().includes(search.toLowerCase())
    );

    return (
      <Section title="Journal" icon={BookOpen} right={<div className="flex items-center gap-2"><TextInput placeholder="Search" value={search} onChange={(e) => setSearch(e.target.value)} className="w-40" /></div>}>
        <div className="grid md:grid-cols-2 gap-4">
          <div>
            <Label>Title</Label>
            <TextInput value={title} onChange={(e) => setTitle(e.target.value)} placeholder="e.g., After the rough morning" />
            <Label className="mt-3">Body</Label>
            <TextArea value={body} onChange={(e) => setBody(e.target.value)} placeholder="Empty the mind. Honest and short is enough." />
            <Label className="mt-3">Tags (comma‑separated)</Label>
            <TextInput value={tags} onChange={(e) => setTags(e.target.value)} placeholder="thoughts, gratitude" />
            <div className="mt-3 flex gap-2">
              <PrimaryButton onClick={() => { if (!title && !body) return; addJournal({ title: title || "Untitled", body, tags: tags.split(",").map((t) => t.trim()).filter(Boolean) }); setTitle(""); setBody(""); setTags(""); }}>Save</PrimaryButton>
              <GhostButton onClick={() => { setTitle(""); setBody(""); setTags(""); }}>Clear</GhostButton>
            </div>
          </div>
          <div className="space-y-3">
            {list.length === 0 && (
              <div className="text-sm text-zinc-500">No entries yet.</div>
            )}
            {list.map((j) => (
              <div key={j.id} className="rounded-xl border border-zinc-200 dark:border-zinc-800 p-3">
                <div className="text-xs text-zinc-500">{j.date}</div>
                <div className="font-semibold">{privacyMask ? masked(j.title) : j.title}</div>
                <div className="text-sm mt-1 whitespace-pre-wrap">{privacyMask ? masked(j.body) : j.body}</div>
                <div className="mt-2 flex flex-wrap gap-1">
                  {j.tags?.map((t, i) => (
                    <Pill key={i} className="bg-zinc-900/10 dark:bg-zinc-100/10">#{t}</Pill>
                  ))}
                </div>
              </div>
            ))}
          </div>
        </div>
      </Section>
    );
  }

  function CBTCard() {
    const [situation, setSituation] = useState("");
    const [thoughts, setThoughts] = useState("");
    const [emotion, setEmotion] = useState("");
    const [altThought, setAltThought] = useState("");
    const [action, setAction] = useState("");

    return (
      <Section title="CBT Thought Record" icon={Brain} right={<Pill>Challenge the story</Pill>}>
        <div className="grid md:grid-cols-2 gap-4">
          <div>
            <Label>Situation</Label>
            <TextInput value={situation} onChange={(e) => setSituation(e.target.value)} placeholder="What happened? Where? With who?" />
            <Label className="mt-3">Automatic thoughts</Label>
            <TextArea value={thoughts} onChange={(e) => setThoughts(e.target.value)} placeholder="What did the mind say?" />
            <Label className="mt-3">Emotion (0–100%)</Label>
            <TextInput value={emotion} onChange={(e) => setEmotion(e.target.value)} placeholder="e.g., fear 70%" />
          </div>
          <div>
            <Label>Balanced thought</Label>
            <TextArea value={altThought} onChange={(e) => setAltThought(e.target.value)} placeholder="A more accurate, compassionate view" />
            <Label className="mt-3">Next action</Label>
            <TextInput value={action} onChange={(e) => setAction(e.target.value)} placeholder="Small, doable step" />
            <div className="mt-3">
              <PrimaryButton onClick={() => { if (!situation && !thoughts) return; addCBT({ situation, thoughts, emotion, altThought, action }); setSituation(""); setThoughts(""); setEmotion(""); setAltThought(""); setAction(""); }}>
                Save note
              </PrimaryButton>
            </div>
          </div>
        </div>
      </Section>
    );
  }

  function TrendsCard() {
    return (
      <Section title="Trends (last 14 days)" icon={TrendingUp}>
        <div className="h-56">
          <ResponsiveContainer width="100%" height="100%">
            <LineChart data={trendData} margin={{ top: 10, right: 20, bottom: 0, left: 0 }}>
              <XAxis dataKey="date" tick={{ fontSize: 12 }} />
              <YAxis domain={[0, 10]} tick={{ fontSize: 12 }} />
              <Tooltip contentStyle={{ background: "rgba(24,24,27,0.9)", border: "1px solid #27272a", color: "white" }} />
              <ReferenceLine y={5} strokeDasharray="3 3" />
              <Line type="monotone" dataKey="urge" strokeWidth={2} dot={false} />
              <Line type="monotone" dataKey="mood" strokeWidth={2} dot={false} />
            </LineChart>
          </ResponsiveContainer>
        </div>
      </Section>
    );
  }

  function QuickAddCraving() {
    const [urge, setUrge] = useState(6);
    const [mins, setMins] = useState(5);
    const [coped, setCoped] = useState(true);

    return (
      <Section title="Quick Log: Craving" icon={AlertTriangle}>
        <div className="grid md:grid-cols-4 gap-4 items-end">
          <div>
            <Label>Urge (0–10)</Label>
            <input type="range" min={0} max={10} value={urge} onChange={(e) => setUrge(Number(e.target.value))} className="w-full" />
            <div className="text-sm text-zinc-600 mt-1">{urge}</div>
          </div>
          <div>
            <Label>Lasted (min)</Label>
            <TextInput type="number" value={mins} onChange={(e) => setMins(Number(e.target.value))} />
          </div>
          <div>
            <Label>Did I cope without using?</Label>
            <select className="w-full rounded-xl border px-3 py-2 text-sm border-zinc-200 dark:border-zinc-700 bg-white/60 dark:bg-zinc-900/60" value={coped ? "yes" : "no"} onChange={(e) => setCoped(e.target.value === "yes")}>
              <option value="yes">Yes</option>
              <option value="no">No</option>
            </select>
          </div>
          <div>
            <PrimaryButton onClick={() => logCraving({ urge, lastedMin: mins, coped })}>Save</PrimaryButton>
          </div>
        </div>
      </Section>
    );
  }

  function SettingsCard() {
    const [name, setName] = useState(state.profile.name);
    const [start, setStart] = useState(state.sobrietyStart);
    const [safe, setSafe] = useState(state.safeWord);
    const [privacy, setPrivacy] = useState(state.privacy);
    const [contacts, setContacts] = useState(state.contacts);

    function updateContact(idx, patch) {
      setContacts((cs) => cs.map((c, i) => (i === idx ? { ...c, ...patch } : c)));
    }

    return (
      <Section title="Settings" icon={ShieldCheck}>
        <div className="grid md:grid-cols-2 gap-4">
          <div>
            <Label>Name (optional)</Label>
            <TextInput value={name} onChange={(e) => setName(e.target.value)} />
            <Label className="mt-3">Sobriety start date</Label>
            <TextInput type="date" value={start} onChange={(e) => setStart(e.target.value)} />
            <Label className="mt-3">Safe word</Label>
            <TextInput value={safe} onChange={(e) => setSafe(e.target.value)} />
            <div className="mt-3 flex items-center gap-2">
              <input id="privacy" type="checkbox" checked={privacy} onChange={(e) => setPrivacy(e.target.checked)} />
              <label htmlFor="privacy" className="text-sm">Privacy mode (mask sensitive text)</label>
            </div>
            <div className="mt-4 flex gap-2">
              <PrimaryButton onClick={() => setState((s) => ({ ...s, profile: { name }, sobrietyStart: start, safeWord: safe, privacy }))}><Save className="w-4 h-4" /> Save</PrimaryButton>
            </div>
          </div>
          <div>
            <Label>Contacts</Label>
            <div className="space-y-3">
              {contacts.map((c, i) => (
                <div key={c.id} className="rounded-xl border border-zinc-200 dark:border-zinc-800 p-3 grid grid-cols-1 md:grid-cols-4 gap-2">
                  <TextInput placeholder="Label" value={c.label} onChange={(e) => updateContact(i, { label: e.target.value })} />
                  <TextInput placeholder="Name" value={c.name} onChange={(e) => updateContact(i, { name: e.target.value })} />
                  <TextInput placeholder="Phone e.g. 0123456789" value={c.phone} onChange={(e) => updateContact(i, { phone: e.target.value })} />
                  <TextInput placeholder="Notes" value={c.notes} onChange={(e) => updateContact(i, { notes: e.target.value })} />
                </div>
              ))}
              <div className="flex gap-2">
                <GhostButton onClick={() => setContacts((cs) => [...cs, { id: crypto.randomUUID(), label: "Support", name: "", phone: "", notes: "" }])}>Add contact</GhostButton>
                <PrimaryButton onClick={() => setState((s) => ({ ...s, contacts }))}>Save contacts</PrimaryButton>
              </div>
            </div>
          </div>
        </div>
      </Section>
    );
  }

  return (
    <div className="min-h-dvh w-full bg-gradient-to-b from-zinc-50 to-white dark:from-black dark:to-zinc-950 text-zinc-900 dark:text-zinc-100">
      <div className="max-w-6xl mx-auto px-4 py-6 md:py-10">
        <Header />

        <div className="mt-6 grid gap-4">
          <div className="rounded-2xl p-4 md:p-5 bg-white/70 dark:bg-zinc-900/60 backdrop-blur ring-1 ring-zinc-200/60 dark:ring-zinc-800 flex items-center justify-between">
            <div className="flex items-center gap-3">
              <Target className="w-5 h-5" />
              <div className="text-sm">Today’s anchor: <span className="font-medium">{affirmToday}</span></div>
            </div>
            <div className="flex items-center gap-2 text-sm">
              <button className={classNames("px-3 py-1.5 rounded-xl", tab === "today" ? "bg-zinc-900 text-white dark:bg-zinc-100 dark:text-zinc-900" : "hover:bg-zinc-100 dark:hover:bg-zinc-800")} onClick={() => setTab("today")}>Today</button>
              <button className={classNames("px-3 py-1.5 rounded-xl", tab === "journal" ? "bg-zinc-900 text-white dark:bg-zinc-100 dark:text-zinc-900" : "hover:bg-zinc-100 dark:hover:bg-zinc-800")} onClick={() => setTab("journal")}>Journals</button>
              <button className={classNames("px-3 py-1.5 rounded-xl", tab === "tools" ? "bg-zinc-900 text-white dark:bg-zinc-100 dark:text-zinc-900" : "hover:bg-zinc-100 dark:hover:bg-zinc-800")} onClick={() => setTab("tools")}>Tools</button>
              <button className={classNames("px-3 py-1.5 rounded-xl", tab === "settings" ? "bg-zinc-900 text-white dark:bg-zinc-100 dark:text-zinc-900" : "hover:bg-zinc-100 dark:hover:bg-zinc-800")} onClick={() => setTab("settings")}>Settings</button>
            </div>
          </div>

          {tab === "today" && (
            <div className="grid grid-cols-1 gap-4">
              <StatsBar />
              <div className="grid md:grid-cols-2 gap-4">
                <CheckInCard />
                <UrgeTimerCard />
              </div>
              <div className="grid md:grid-cols-2 gap-4">
                <BreathingCard />
                <SOSCard />
              </div>
              <div className="grid md:grid-cols-2 gap-4">
                <ReasonsCard />
                <TrendsCard />
              </div>
              <QuickAddCraving />
            </div>
          )}

          {tab === "journal" && (
            <div className="grid grid-cols-1 gap-4">
              <JournalsCard />
              <CBTCard />
            </div>
          )}

          {tab === "tools" && (
            <div className="grid md:grid-cols-2 gap-4">
              <UrgeTimerCard />
              <BreathingCard />
              <ReasonsCard />
              <SOSCard />
            </div>
          )}

          {tab === "settings" && (
            <div className="grid grid-cols-1 gap-4">
              <SettingsCard />
            </div>
          )}
        </div>

        <div className="mt-6 text-xs text-zinc-500 text-center">
          Built with respect and privacy. Data stays in your browser. This is not medical advice; reach local emergency services if you’re in danger.
        </div>
      </div>
    </div>
  );
}
