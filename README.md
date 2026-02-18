import React, { useState, useEffect } from 'react';
import { PieChart, Pie, Cell, ResponsiveContainer, Tooltip } from 'recharts';
import { Plus, TrendingUp, TrendingDown, Wallet, PieChart as PieChartIcon, Trash2, Edit3, Check, X, AlertCircle } from 'lucide-react';

const App = () => {
  // Portföy Durumu - Başlangıç Verileri
  const [portfolio, setPortfolio] = useState([
    { id: 1, symbol: 'ARTMS', name: 'Artemis Halı', lots: 50, cost: 25.35, currentPrice: 32.40 },
    { id: 2, symbol: 'OBAMS', name: 'Oba Makarnacılık', lots: 100, cost: 39.24, currentPrice: 45.10 },
    { id: 3, symbol: 'LMKDC', name: 'Limak Doğu Anadolu', lots: 200, cost: 16.20, currentPrice: 14.80 },
  ]);

  const [newStock, setNewStock] = useState({ symbol: '', lots: '', cost: '' });
  const [editingId, setEditingId] = useState(null);
  const [tempPrice, setTempPrice] = useState('');
  const [error, setError] = useState('');

  // Hata mesajını otomatik temizleme
  useEffect(() => {
    if (error) {
      const timer = setTimeout(() => setError(''), 3000);
      return () => clearTimeout(timer);
    }
  }, [error]);

  // Hesaplamalar
  const totalValue = portfolio.reduce((acc, stock) => acc + (stock.lots * stock.currentPrice), 0);
  const totalCost = portfolio.reduce((acc, stock) => acc + (stock.lots * stock.cost), 0);
  const totalProfitLoss = totalValue - totalCost;
  const profitPercentage = totalCost > 0 ? ((totalProfitLoss / totalCost) * 100).toFixed(2) : 0;

  // Yeni Hisse Ekleme
  const addStock = () => {
    const { symbol, lots, cost } = newStock;
    if (!symbol || !lots || !cost) {
      setError('Lütfen tüm alanları doldurunuz.');
      return;
    }
    const stockEntry = {
      id: Date.now(),
      symbol: symbol.toUpperCase().trim(),
      name: symbol.toUpperCase().trim() + " (Halka Arz)",
      lots: parseFloat(lots),
      cost: parseFloat(cost),
      currentPrice: parseFloat(cost)
    };
    setPortfolio(prev => [...prev, stockEntry]);
    setNewStock({ symbol: '', lots: '', cost: '' });
  };

  // Hisse Silme
  const removeStock = (id) => {
    setPortfolio(prev => prev.filter(s => s.id !== id));
  };

  // Fiyat Düzenleme
  const savePrice = (id) => {
    const price = parseFloat(tempPrice);
    if (isNaN(price)) {
      setError('Geçerli bir fiyat giriniz.');
      return;
    }
    setPortfolio(prev => prev.map(s => s.id === id ? { ...s, currentPrice: price } : s));
    setEditingId(null);
  };

  const pieData = portfolio.map(s => ({ name: s.symbol, value: s.lots * s.currentPrice }));
  const COLORS = ['#818cf8', '#34d399', '#fbbf24', '#f87171', '#a78bfa', '#fb7185'];

  return (
    <div className="min-h-screen bg-[#0f172a] text-slate-100 font-sans pb-12 transition-colors duration-300">
      {error && (
        <div className="fixed top-20 right-4 z-[100] bg-rose-600 text-white px-6 py-3 rounded-2xl shadow-2xl flex items-center gap-2 animate-bounce">
          <AlertCircle size={20} />
          <span className="font-bold text-sm">{error}</span>
        </div>
      )}

      <nav className="bg-[#1e293b]/80 backdrop-blur-md border-b border-slate-700/50 px-6 py-4 sticky top-0 z-50 shadow-xl">
        <div className="max-w-7xl mx-auto flex justify-between items-center">
          <div className="flex items-center gap-3">
            <div className="bg-indigo-500 p-2 rounded-xl text-white shadow-lg">
              <Wallet size={24} />
            </div>
            <div>
              <h1 className="text-xl font-bold text-white leading-tight">Portföy Takip</h1>
              <p className="text-[10px] text-slate-400 font-bold uppercase tracking-widest">2026 Halka Arz Sezonu</p>
            </div>
          </div>
          <p className="text-xs font-bold text-indigo-400">{new Date().toLocaleDateString('tr-TR')}</p>
        </div>
      </nav>

      <div className="max-w-7xl mx-auto p-4 md:p-8">
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
          <div className="bg-[#1e293b] p-6 rounded-3xl border border-slate-700/50">
            <p className="text-slate-400 text-xs font-bold uppercase tracking-wider">Toplam Varlık</p>
            <h2 className="text-2xl font-black mt-2">₺{totalValue.toLocaleString('tr-TR')}</h2>
          </div>
          <div className="bg-[#1e293b] p-6 rounded-3xl border border-slate-700/50">
            <p className="text-slate-400 text-xs font-bold uppercase tracking-wider">Net Kar / Zarar</p>
            <h2 className={`text-2xl font-black mt-2 ${totalProfitLoss >= 0 ? 'text-emerald-400' : 'text-rose-400'}`}>
              %{profitPercentage} Getiri
            </h2>
          </div>
          <div className="bg-[#1e293b] p-6 rounded-3xl border border-slate-700/50 text-slate-400">
            <p className="text-xs font-bold uppercase tracking-wider">Hisse Adedi</p>
            <h2 className="text-2xl font-black mt-2 text-white">{portfolio.length}</h2>
          </div>
          <div className="bg-gradient-to-br from-indigo-500 to-purple-600 p-6 rounded-3xl shadow-xl text-white">
            <p className="text-indigo-100 text-xs font-bold uppercase tracking-wider">Boştaki Bakiye</p>
            <h2 className="text-2xl font-black mt-2">₺12.450,00</h2>
          </div>
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
          <div className="lg:col-span-2 space-y-6">
            <div className="bg-[#1e293b] rounded-[2rem] border border-slate-700/50 overflow-hidden">
              <div className="p-6 border-b border-slate-700/50 bg-[#1e293b]/50 flex items-center gap-2">
                <span className="w-1.5 h-6 bg-indigo-500 rounded-full"></span>
                <h3 className="font-bold text-white text-lg">Portföy Detayları</h3>
              </div>
              <div className="overflow-x-auto text-sm">
                <table className="w-full text-left">
                  <thead className="bg-[#0f172a]/30">
                    <tr className="text-slate-500 text-[10px] uppercase font-black tracking-widest border-b border-slate-700/50">
                      <th className="px-8 py-4">Hisse</th>
                      <th className="px-6 py-4 text-right">Maliyet / Güncel</th>
                      <th className="px-6 py-4 text-right">Lot</th>
                      <th className="px-6 py-4 text-right">K/Z</th>
                      <th className="px-8 py-4 text-center">İşlem</th>
                    </tr>
                  </thead>
                  <tbody className="divide-y divide-slate-700/50">
                    {portfolio.map((stock) => {
                      const stockPL = (stock.currentPrice - stock.cost) * stock.lots;
                      return (
                        <tr key={stock.id} className="hover:bg-slate-800/40">
                          <td className="px-8 py-5">
                            <div className="font-black text-indigo-300">{stock.symbol}</div>
                          </td>
                          <td className="px-6 py-5 text-right">
                            <div className="text-xs text-slate-500">₺{stock.cost}</div>
                            {editingId === stock.id ? (
                              <div className="flex items-center justify-end gap-1">
                                <input type="number" className="w-16 bg-slate-700 rounded p-1" value={tempPrice} onChange={(e) => setTempPrice(e.target.value)} autoFocus />
                                <button onClick={() => savePrice(stock.id)} className="text-emerald-400"><Check size={14}/></button>
                              </div>
                            ) : (
                              <div className="cursor-pointer flex items-center justify-end gap-1" onClick={() => {setEditingId(stock.id); setTempPrice(stock.currentPrice)}}>
                                <span className="font-bold">₺{stock.currentPrice}</span>
                                <Edit3 size={10} className="text-slate-500" />
                              </div>
                            )}
                          </td>
                          <td className="px-6 py-5 text-right font-bold">{stock.lots}</td>
                          <td className={`px-6 py-5 text-right font-black ${stockPL >= 0 ? 'text-emerald-400' : 'text-rose-400'}`}>
                            ₺{stockPL.toLocaleString()}
                          </td>
                          <td className="px-8 py-5 text-center">
                            <button onClick={() => removeStock(stock.id)} className="text-slate-600 hover:text-rose-400"><Trash2 size={16}/></button>
                          </td>
                        </tr>
                      );
                    })}
                  </tbody>
                </table>
              </div>
            </div>

            <div className="bg-[#1e293b] p-8 rounded-[2rem] border border-slate-700/50">
              <h3 className="font-bold text-white mb-6 flex items-center gap-2"><Plus size={20} className="text-indigo-400" /> Hisse Kayıt</h3>
              <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
                <input type="text" placeholder="Sembol" className="p-3 bg-[#0f172a] rounded-xl outline-none border border-transparent focus:border-indigo-500/50" value={newStock.symbol} onChange={(e) => setNewStock({...newStock, symbol: e.target.value})} />
                <input type="number" placeholder="Lot" className="p-3 bg-[#0f172a] rounded-xl outline-none border border-transparent focus:border-indigo-500/50" value={newStock.lots} onChange={(e) => setNewStock({...newStock, lots: e.target.value})} />
                <input type="number" placeholder="Alış Fiyatı" className="p-3 bg-[#0f172a] rounded-xl outline-none border border-transparent focus:border-indigo-500/50" value={newStock.cost} onChange={(e) => setNewStock({...newStock, cost: e.target.value})} />
                <button onClick={addStock} className="bg-indigo-500 text-white rounded-xl font-bold uppercase tracking-widest hover:bg-indigo-600 transition-all">Ekle</button>
              </div>
            </div>
          </div>

          <div className="bg-[#1e293b] p-8 rounded-[2rem] border border-slate-700/50 h-fit sticky top-24">
            <h3 className="font-bold text-white mb-6 flex items-center gap-2"><PieChartIcon size={20} className="text-indigo-400" /> Varlık Dağılımı</h3>
            <div className="h-64 relative">
              <ResponsiveContainer width="100%" height="100%">
                <PieChart>
                  <Pie data={pieData} cx="50%" cy="50%" innerRadius={60} outerRadius={80} paddingAngle={5} dataKey="value" stroke="none">
                    {pieData.map((entry, index) => <Cell key={index} fill={COLORS[index % COLORS.length]} />)}
                  </Pie>
                  <Tooltip contentStyle={{ backgroundColor: '#1e293b', border: 'none', borderRadius: '10px' }} />
                </PieChart>
              </ResponsiveContainer>
              <div className="absolute inset-0 flex flex-col items-center justify-center pointer-events-none">
                <span className="text-[10px] font-bold text-slate-500 uppercase">Toplam</span>
                <span className="text-lg font-black text-white">₺{Math.round(totalValue / 1000)}K</span>
              </div>
            </div>
            <div className="mt-8 space-y-2">
              {pieData.map((entry, index) => (
                <div key={index} className="flex justify-between text-xs font-bold text-slate-400">
                  <span className="flex items-center gap-2">
                    <div className="w-2 h-2 rounded-full" style={{backgroundColor: COLORS[index % COLORS.length]}}></div>
                    {entry.name}
                  </span>
                  <span className="text-indigo-400">%{((entry.value / (totalValue || 1)) * 100).toFixed(1)}</span>
                </div>
              ))}
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default App;
