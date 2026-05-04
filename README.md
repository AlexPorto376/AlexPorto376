import React from 'react';
import { Terminal, Cpu, Shield, Activity, Code, Globe, Zap, Mail, Linkedin, Database } from 'lucide-react';

const App = () => {
  const techStack = [
    { name: 'Python', color: 'text-blue-400', bg: 'bg-blue-400/10' },
    { name: 'TensorFlow', color: 'text-orange-400', bg: 'bg-orange-400/10' },
    { name: 'Linux', color: 'text-yellow-400', bg: 'bg-yellow-400/10' },
    { name: 'Cybersecurity', color: 'text-red-400', bg: 'bg-red-400/10' },
    { name: 'Git', color: 'text-orange-500', bg: 'bg-orange-500/10' },
    { name: 'MySQL', color: 'text-blue-300', bg: 'bg-blue-300/10' },
  ];

  const projects = [
    { id: '01', name: 'RISK_SHIELD', protocol: 'Python/Logic', desc: 'Sistema autônomo de gestão de risco financeiro.', status: 'ACTIVE' },
    { id: '02', name: 'NEURAL_LAB', protocol: 'Deep Learning', desc: 'Modelagem de RNAs para predição de padrões.', status: 'TESTING' },
    { id: '03', name: 'CYBER_SCAN', protocol: 'Security', desc: 'Scanner de vulnerabilidades para redes locais.', status: 'STANDBY' },
  ];

  return (
    <div className="min-h-screen bg-[#0a0a0c] text-slate-300 p-4 md:p-8 font-mono">
      {/* Background Decor */}
      <div className="fixed top-0 left-0 w-full h-full overflow-hidden pointer-events-none z-0">
        <div className="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] bg-blue-600/10 rounded-full blur-[120px]"></div>
        <div className="absolute bottom-[-10%] right-[-10%] w-[40%] h-[40%] bg-purple-600/10 rounded-full blur-[120px]"></div>
      </div>

      <div className="max-w-5xl mx-auto relative z-10 space-y-6">
        
        {/* HEADER - GLASSMORPHISM BANNER */}
        <div className="relative group overflow-hidden rounded-2xl border border-white/10 bg-white/5 backdrop-blur-xl p-8 md:p-12 shadow-2xl">
          <div className="absolute top-0 right-0 p-4 opacity-20">
            <Activity size={120} strokeWidth={1} className="text-blue-500 animate-pulse" />
          </div>
          
          <div className="relative">
            <div className="flex items-center gap-2 mb-4">
              <span className="h-2 w-2 rounded-full bg-green-500 animate-ping"></span>
              <span className="text-[10px] tracking-[0.2em] text-blue-400 uppercase font-bold">System Status: Operational</span>
            </div>
            
            <h1 className="text-5xl md:text-7xl font-black tracking-tighter text-transparent bg-clip-text bg-gradient-to-r from-white via-blue-200 to-blue-500 mb-2">
              ALEX PORTO
            </h1>
            <p className="text-lg md:text-xl text-slate-400 flex items-center gap-2">
              <Code size={20} className="text-blue-400" />
              Neural Architecture & Automation Engineer
            </p>
          </div>
        </div>

        {/* MAIN GRID */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          
          {/* ABOUT ME CARD */}
          <div className="md:col-span-2 rounded-2xl border border-white/5 bg-white/5 backdrop-blur-md p-6 hover:border-blue-500/30 transition-all duration-500">
            <h3 className="text-sm font-bold text-blue-400 mb-4 flex items-center gap-2 tracking-widest uppercase">
              <Terminal size={16} /> Core_System_Brief
            </h3>
            <p className="text-slate-400 leading-relaxed mb-6">
              Especialista em transformar lógica pura em automação. Focado na convergência entre <span className="text-white">Inteligência Artificial</span> e <span className="text-white">Segurança Digital</span>. Desenvolvedor de ferramentas de precisão para o mercado financeiro e análise de dados complexos.
            </p>
            
            <div className="grid grid-cols-2 md:grid-cols-3 gap-3">
              {techStack.map((tech) => (
                <div key={tech.name} className={`${tech.bg} ${tech.color} border border-white/5 rounded-lg px-3 py-2 text-xs font-bold flex items-center justify-center gap-2 hover:scale-105 transition-transform`}>
                  {tech.name}
                </div>
              ))}
            </div>
          </div>

          {/* HARDWARE / SETUP CARD */}
          <div className="rounded-2xl border border-white/5 bg-white/5 backdrop-blur-md p-6 border-l-blue-500/50 border-l-2">
            <h3 className="text-sm font-bold text-slate-400 mb-4 flex items-center gap-2 tracking-widest uppercase">
              <Cpu size={16} /> Processing_Unit
            </h3>
            <ul className="space-y-4 text-xs">
              <li className="flex justify-between border-b border-white/5 pb-2">
                <span className="text-slate-500">CPU</span>
                <span className="text-blue-300">Ryzen 5 5500</span>
              </li>
              <li className="flex justify-between border-b border-white/5 pb-2">
                <span className="text-slate-500">GPU/Visual</span>
                <span className="text-blue-300">Odyssey G5 32"</span>
              </li>
              <li className="flex justify-between border-b border-white/5 pb-2">
                <span className="text-slate-500">Kernel</span>
                <span className="text-blue-300">Linux / Windows</span>
              </li>
              <li className="flex justify-between">
                <span className="text-slate-500">Location</span>
                <span className="text-blue-300 italic flex items-center gap-1">
                  <Globe size={12} /> Santa Maria, DF
                </span>
              </li>
            </ul>
          </div>

        </div>

        {/* PROJECTS SECTION */}
        <div className="rounded-2xl border border-white/5 bg-white/5 backdrop-blur-md p-6">
          <h3 className="text-sm font-bold text-blue-400 mb-6 flex items-center gap-2 tracking-widest uppercase">
            <Shield size={16} /> Encrypted_Projects_Module
          </h3>
          <div className="overflow-x-auto">
            <table className="w-full text-left text-sm">
              <thead>
                <tr className="text-slate-500 border-b border-white/10">
                  <th className="pb-4 font-medium">ID</th>
                  <th className="pb-4 font-medium">MODULE_NAME</th>
                  <th className="pb-4 font-medium">PROTOCOL</th>
                  <th className="pb-4 font-medium hidden md:table-cell">LOGIC_SUMMARY</th>
                  <th className="pb-4 font-medium text-right">STATUS</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-white/5">
                {projects.map((proj) => (
                  <tr key={proj.id} className="group hover:bg-white/5 transition-colors">
                    <td className="py-4 text-slate-600 group-hover:text-blue-400 transition-colors font-bold">{proj.id}</td>
                    <td className="py-4 text-white font-bold">{proj.name}</td>
                    <td className="py-4 font-mono text-[11px] text-blue-300/70">{proj.protocol}</td>
                    <td className="py-4 text-slate-400 text-xs hidden md:table-cell">{proj.desc}</td>
                    <td className="py-4 text-right">
                      <span className={`px-2 py-1 rounded text-[10px] font-black ${proj.status === 'ACTIVE' ? 'bg-green-500/20 text-green-400 border border-green-500/50' : 'bg-yellow-500/10 text-yellow-500 border border-yellow-500/20'}`}>
                        {proj.status}
                      </span>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>

        {/* FOOTER - CONTACT */}
        <div className="flex flex-col md:flex-row justify-between items-center gap-6 p-4">
          <div className="flex gap-4">
            <button className="flex items-center gap-2 px-6 py-3 bg-blue-600 text-white rounded-full font-bold hover:bg-blue-500 transition-all shadow-[0_0_20px_rgba(37,99,235,0.4)]">
              <Mail size={18} /> Connect Server
            </button>
            <button className="flex items-center gap-2 px-6 py-3 border border-white/10 bg-white/5 rounded-full font-bold hover:bg-white/10 transition-all">
              <Linkedin size={18} /> Protocol_LinkedIn
            </button>
          </div>
          <div className="text-[10px] text-slate-600 uppercase tracking-[0.3em] text-center md:text-right">
            Neural Interface v4.0.0 <br />
            Authored by: AlexPorto_System
          </div>
        </div>

      </div>
    </div>
  );
};

export default App;
