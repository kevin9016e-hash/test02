# test02
test02
import React, { useState, useMemo, useEffect, useRef } from 'react';
import { 
  LineChart, Line, BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, 
  AreaChart, Area, ComposedChart
} from 'recharts';
import { 
  LayoutDashboard, AlertTriangle, TrendingUp, MessageSquare, 
  Search, Bell, Settings, Package, ChevronDown, Activity, Sparkles, Send
} from 'lucide-react';

// --- 模擬資料庫 (解析自您提供的 Excel/CSV 清潔用品採購明細) ---
const EXCEL_DATABASE = [
  { name: '衛生紙', unit: '箱', data: [39, 54, 59, 47, 45, 50, 57, 54, 57, 49, 44, 61] },
  { name: '擦手紙', unit: '箱', data: [62, 77, 90, 78, 67, 81, 83, 95, 83, 79, 73, 91] },
  { name: '馬桶座墊紙', unit: '箱', data: [0, 1, 2, 3, 2, 2, 1, 2, 3, 1, 4, 1] },
  { name: '洗碗精', unit: '箱', data: [1, 1, 2, 2, 2, 2, 2, 3, 4, 0, 3, 3] },
  { name: '洗手慕絲', unit: '箱', data: [1, 1, 1, 2, 3, 2, 2, 2, 5, 0, 1, 2] },
  { name: '菜渣袋', unit: '包', data: [8, 0, 12, 5, 10, 5, 12, 18, 10, 0, 10, 10] },
  { name: '除臭劑', unit: '箱', data: [12, 0, 12, 0, 12, 0, 24, 0, 12, 12, 12, 12] },
  { name: '傘套', unit: '包', data: [0, 0, 0, 5, 0, 0, 0, 0, 0, 10, 0, 15] },
];

const MONTHS = ['1月', '2月', '3月', '4月', '5月', '6月', '7月', '8月', '9月', '10月', '11月', '12月'];

// --- 核心邏輯演算法 ---

// 1. 計算滾動式三個月移動平均與異常偵測 (提案第二階段)
const calculateAnomalies = (db) => {
  let anomalies = [];
  db.forEach(item => {
    for (let i = 3; i < item.data.length; i++) {
      const current = item.data[i];
      const past3Months = [item.data[i-1], item.data[i-2], item.data[i-3]];
      const avg = past3Months.reduce((a, b) => a + b, 0) / 3;
      
      // 異常定義：超出三個月平均 1.5 倍，且數量大於 5 (排除極小基數的雜訊)
      if (avg > 0 && current > avg * 1.5 && current > 5) {
        anomalies.push({
          item: item.name,
          month: MONTHS[i],
          value: current,
          average: avg.toFixed(1),
          ratio: (current / avg).toFixed(2),
          unit: item.unit
        });
      }
    }
  });
  return anomalies.sort((a, b) => b.ratio - a.ratio); // 依嚴重程度排序
};

// 2. AI 時間序列預測 (提案第三階段 - Prototype 模擬 Prophet/ARIMA)
const generateForecast = (itemData, eventMultiplier = 1.0) => {
  const data = itemData.data;
  const last3 = data.slice(-3);
  const recentTrend = (last3[2] - last3[0]) / 2; // 簡單趨勢斜率
  const baseAvg = data.reduce((a, b) => a + b, 0) / data.length; // 年度基線
  
  // 模擬未來 3 個月 (明年 Q1)
  const forecast = [];
  let currentValue = data[data.length - 1];
  
  for (let i = 1; i <= 3; i++) {
    // 結合基線回歸與近期趨勢
    let predicted = (currentValue + recentTrend + baseAvg) / 2;
    // 加入活動加權係數
    predicted = predicted * eventMultiplier;
    // 加入 10% 安全庫存
    let safeStock = predicted * 1.1; 
    
    forecast.push({
      month: `明年 ${i}月`,
      預測用量: Math.round(predicted),
      建議採購量: Math.ceil(safeStock)
    });
    currentValue = predicted; // 滾動預測
  }
  return forecast;
};

// --- 主元件 ---
export default function App() {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [selectedItem, setSelectedItem] = useState(EXCEL_DATABASE[0].name);
  const [eventFactor, setEventFactor] = useState(1.0); // 1.0 一般, 1.2 選舉, 1.4 賽事
  const [chatMessages, setChatMessages] = useState([
    { role: 'ai', content: '您好！我是零缺席後勤組的 AI 助理。您可以問我關於歷史用量、異常狀況，或是下季的預測採購量。' }
  ]);
  const [chatInput, setChatInput] = useState('');

  const anomalies = useMemo(() => calculateAnomalies(EXCEL_DATABASE), []);
  const currentItemData = useMemo(() => EXCEL_DATABASE.find(i => i.name === selectedItem), [selectedItem]);
  
  // 準備圖表資料
  const chartData = useMemo(() => {
    return MONTHS.map((m, index) => ({
      month: m,
      實際用量: currentItemData.data[index]
    }));
  }, [currentItemData]);

  const forecastData = useMemo(() => generateForecast(currentItemData, eventFactor), [currentItemData, eventFactor]);

  // 模擬合併歷史與預測的圖表資料
  const combinedChartData = useMemo(() => {
    const hist = chartData.map(d => ({ month: d.month, 實際用量: d.實際用量, 預測用量: null }));
    const fore = forecastData.map(d => ({ month: d.month, 實際用量: null, 預測用量: d.預測用量 }));
    return [...hist, ...fore];
  }, [chartData, forecastData]);

  // 處理自然語言查詢 (提案第四階段)
  const handleChatSubmit = (e) => {
    e.preventDefault();
    if (!chatInput.trim()) return;

    const newMsgs = [...chatMessages, { role: 'user', content: chatInput }];
    setChatMessages(newMsgs);
    
    // 簡單的關鍵字 NLP 模擬
    setTimeout(() => {
      let response = "抱歉，我還在學習中。您可以嘗試問我：「下季衛生紙建議採購量？」或「今年有哪些用量異常？」";
      
      if (chatInput.includes('異常') || chatInput.includes('浪費')) {
        response = `系統分析顯示，年度共有 ${anomalies.length} 筆異常領用。其中最嚴重的是「${anomalies[0].item}」在 ${anomalies[0].month}，用量達 ${anomalies[0].value}${anomalies[0].unit}，是三個月平均的 ${anomalies[0].ratio} 倍。建議請管理人員進行審核。`;
      } else if (chatInput.includes('下季') || chatInput.includes('建議') || chatInput.includes('預測')) {
        // 尋找品項關鍵字
        const targetItem = EXCEL_DATABASE.find(i => chatInput.includes(i.name)) || currentItemData;
        const q1Forecast = generateForecast(targetItem, 1.0);
        const total = q1Forecast.reduce((sum, f) => sum + f.建議採購量, 0);
        response = `根據時間序列與季節性模型預測，${targetItem.name} 明年第一季的總預測需求為 ${total - Math.ceil(total * 0.1)} ${targetItem.unit}。加上 10% 的安全庫存後，建議採購量為 **${total} ${targetItem.unit}**。`;
      }

      setChatMessages([...newMsgs, { role: 'ai', content: response }]);
    }, 800);
    
    setChatInput('');
  };

  return (
    <div className="flex h-screen bg-gray-50 font-sans text-gray-800">
      {/* 左側 Sidebar */}
      <aside className="w-64 bg-slate-900 text-white flex flex-col shadow-xl z-10">
        <div className="p-6 flex items-center gap-3 border-b border-slate-700">
          <Sparkles className="text-blue-400 w-6 h-6" />
          <h1 className="font-bold text-lg tracking-wide">零缺席後勤組</h1>
        </div>
        <nav className="flex-1 p-4 space-y-2">
          <NavItem active={activeTab === 'dashboard'} onClick={() => setActiveTab('dashboard')} icon={<LayoutDashboard />} label="全區耗材總覽" />
          <NavItem active={activeTab === 'anomaly'} onClick={() => setActiveTab('anomaly')} icon={<AlertTriangle />} label="異常偵測警示" badge={anomalies.length} />
          <NavItem active={activeTab === 'forecast'} onClick={() => setActiveTab('forecast')} icon={<TrendingUp />} label="AI 預測模型" />
          <NavItem active={activeTab === 'nlp'} onClick={() => setActiveTab('nlp')} icon={<MessageSquare />} label="AI 智能查詢" />
        </nav>
        <div className="p-4 border-t border-slate-700 text-xs text-slate-400">
          <p>資料來源: 清潔用品採購明細.xlsx</p>
          <p className="mt-1">系統狀態: <span className="text-emerald-400">連線正常</span></p>
        </div>
      </aside>

      {/* 右側主內容區 */}
      <main className="flex-1 flex flex-col h-screen overflow-hidden">
        {/* Top Header */}
        <header className="bg-white h-16 border-b flex items-center justify-between px-6 shadow-sm z-0">
          <h2 className="text-xl font-semibold text-gray-700">
            {activeTab === 'dashboard' && '耗材總覽 Dashboard'}
            {activeTab === 'anomaly' && '異常用量即時提醒'}
            {activeTab === 'forecast' && 'AI 預測與安全庫存建議'}
            {activeTab === 'nlp' && '自然語言查詢介面'}
          </h2>
          <div className="flex items-center gap-4 text-gray-500">
            <button className="relative p-2 hover:bg-gray-100 rounded-full transition">
              <Bell className="w-5 h-5" />
              {anomalies.length > 0 && (
                <span className="absolute top-1 right-1 w-2.5 h-2.5 bg-red-500 rounded-full border-2 border-white"></span>
              )}
            </button>
            <div className="w-8 h-8 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center font-bold">
              曹
            </div>
          </div>
        </header>

        {/* 內容區域 */}
        <div className="flex-1 overflow-auto p-6">
          
          {/* TAB 1: Dashboard (總覽) */}
          {activeTab === 'dashboard' && (
            <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
              {/* KPIs */}
              <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
                <MetricCard title="納管品項總數" value={EXCEL_DATABASE.length} icon={<Package className="text-blue-500"/>} />
                <MetricCard title="歷史資料時間跨度" value="12 個月" icon={<Activity className="text-indigo-500"/>} />
                <MetricCard title="偵測到異常紀錄" value={`${anomalies.length} 筆`} icon={<AlertTriangle className="text-amber-500"/>} alert />
                <MetricCard title="AI 預測狀態" value="已啟用" subtitle="支援 Prophet 演算法模擬" icon={<Sparkles className="text-emerald-500"/>} />
              </div>

              {/* Charts */}
              <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div className="lg:col-span-2 bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
                  <div className="flex justify-between items-center mb-6">
                    <h3 className="font-semibold text-lg">年度用量走勢</h3>
                    <select 
                      className="bg-gray-50 border border-gray-200 text-gray-700 rounded-lg px-3 py-1.5 focus:ring-2 focus:ring-blue-500 outline-none"
                      value={selectedItem}
                      onChange={(e) => setSelectedItem(e.target.value)}
                    >
                      {EXCEL_DATABASE.map(item => (
                        <option key={item.name} value={item.name}>{item.name}</option>
                      ))}
                    </select>
                  </div>
                  <div className="h-72 w-full">
                    <ResponsiveContainer width="100%" height="100%">
                      <AreaChart data={chartData}>
                        <defs>
                          <linearGradient id="colorUsage" x1="0" y1="0" x2="0" y2="1">
                            <stop offset="5%" stopColor="#3b82f6" stopOpacity={0.3}/>
                            <stop offset="95%" stopColor="#3b82f6" stopOpacity={0}/>
                          </linearGradient>
                        </defs>
                        <CartesianGrid strokeDasharray="3 3" vertical={false} stroke="#e5e7eb" />
                        <XAxis dataKey="month" stroke="#9ca3af" fontSize={12} tickLine={false} axisLine={false} />
                        <YAxis stroke="#9ca3af" fontSize={12} tickLine={false} axisLine={false} />
                        <Tooltip contentStyle={{ borderRadius: '8px', border: 'none', boxShadow: '0 4px 6px -1px rgb(0 0 0 / 0.1)' }} />
                        <Area type="monotone" dataKey="實際用量" stroke="#3b82f6" strokeWidth={3} fillOpacity={1} fill="url(#colorUsage)" />
                      </AreaChart>
                    </ResponsiveContainer>
                  </div>
                </div>

                <div className="bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
                  <h3 className="font-semibold text-lg mb-6">品項年度總領用排行</h3>
                  <div className="h-72 w-full">
                    <ResponsiveContainer width="100%" height="100%">
                      <BarChart data={EXCEL_DATABASE.map(item => ({ name: item.name, total: item.data.reduce((a,b)=>a+b,0) })).sort((a,b)=>b.total-a.total).slice(0, 5)} layout="vertical">
                        <CartesianGrid strokeDasharray="3 3" horizontal={false} stroke="#e5e7eb" />
                        <XAxis type="number" stroke="#9ca3af" fontSize={12} hide />
                        <YAxis dataKey="name" type="category" width={80} stroke="#6b7280" fontSize={12} tickLine={false} axisLine={false} />
                        <Tooltip cursor={{fill: '#f3f4f6'}} contentStyle={{ borderRadius: '8px', border: 'none' }}/>
                        <Bar dataKey="total" fill="#6366f1" radius={[0, 4, 4, 0]} barSize={20} />
                      </BarChart>
                    </ResponsiveContainer>
                  </div>
                </div>
              </div>
            </div>
          )}

          {/* TAB 2: Anomaly (異常偵測) */}
          {activeTab === 'anomaly' && (
            <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
              <div className="bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
                <div className="flex items-center gap-2 mb-2">
                  <AlertTriangle className="text-amber-500 w-6 h-6" />
                  <h3 className="font-semibold text-xl">異常用量自動標記</h3>
                </div>
                <p className="text-gray-500 mb-6">根據系統運算（滾動式三個月移動平均），以下品項在特定月份超出平均值 1.5 倍，需主管注意與審核。</p>
                
                <div className="overflow-x-auto">
                  <table className="w-full text-left border-collapse">
                    <thead>
                      <tr className="bg-gray-50 text-gray-600 text-sm border-b">
                        <th className="py-3 px-4 font-medium">品項名稱</th>
                        <th className="py-3 px-4 font-medium">發生月份</th>
                        <th className="py-3 px-4 font-medium">實際領用量</th>
                        <th className="py-3 px-4 font-medium">前三月平均</th>
                        <th className="py-3 px-4 font-medium">超出倍數</th>
                        <th className="py-3 px-4 font-medium">系統建議行動</th>
                      </tr>
                    </thead>
                    <tbody>
                      {anomalies.map((anomaly, idx) => (
                        <tr key={idx} className="border-b border-gray-100 hover:bg-red-50/50 transition">
                          <td className="py-4 px-4 font-medium text-gray-800">{anomaly.item}</td>
                          <td className="py-4 px-4 text-gray-600">{anomaly.month}</td>
                          <td className="py-4 px-4 font-bold text-red-600">{anomaly.value} {anomaly.unit}</td>
                          <td className="py-4 px-4 text-gray-500">{anomaly.average} {anomaly.unit}</td>
                          <td className="py-4 px-4">
                            <span className="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-red-100 text-red-800">
                              {anomaly.ratio}x 倍
                            </span>
                          </td>
                          <td className="py-4 px-4 text-sm text-gray-500">
                            查核領用單位、確認是否有特殊專案
                          </td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            </div>
          )}

          {/* TAB 3: Forecast (AI 預測) */}
          {activeTab === 'forecast' && (
            <div className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
              <div className="bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
                <div className="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
                  <div>
                    <h3 className="font-semibold text-xl">智慧預測與安全庫存建議</h3>
                    <p className="text-gray-500 text-sm mt-1">導入時間序列趨勢，分析歷史規律自動產出採購建議。</p>
                  </div>
                  
                  <div className="flex items-center gap-3">
                    <select 
                      className="bg-white border border-gray-300 text-gray-700 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 shadow-sm"
                      value={selectedItem}
                      onChange={(e) => setSelectedItem(e.target.value)}
                    >
                      {EXCEL_DATABASE.map(item => (
                        <option key={item.name} value={item.name}>{item.name}</option>
                      ))}
                    </select>
                  </div>
                </div>

                {/* 加權係數控制器 */}
                <div className="flex flex-wrap items-center gap-3 mb-8 p-4 bg-slate-50 rounded-lg border border-slate-100">
                  <span className="text-sm font-medium text-slate-700 mr-2 flex items-center gap-2">
                    <Sparkles className="w-4 h-4 text-amber-500" /> 活動月份加權係數模擬：
                  </span>
                  <button onClick={() => setEventFactor(1.0)} className={`px-4 py-1.5 rounded-full text-sm font-medium transition ${eventFactor === 1.0 ? 'bg-blue-600 text-white shadow' : 'bg-white text-gray-600 border border-gray-200 hover:bg-gray-50'}`}>
                    一般月份 (x1.0)
                  </button>
                  <button onClick={() => setEventFactor(1.2)} className={`px-4 py-1.5 rounded-full text-sm font-medium transition ${eventFactor === 1.2 ? 'bg-indigo-600 text-white shadow' : 'bg-white text-gray-600 border border-gray-200 hover:bg-gray-50'}`}>
                    選舉月加權 (x1.2)
                  </button>
                  <button onClick={() => setEventFactor(1.4)} className={`px-4 py-1.5 rounded-full text-sm font-medium transition ${eventFactor === 1.4 ? 'bg-purple-600 text-white shadow' : 'bg-white text-gray-600 border border-gray-200 hover:bg-gray-50'}`}>
                    大型賽事加權 (x1.4)
                  </button>
                </div>

                {/* 預測圖表 */}
                <div className="h-80 w-full mb-8">
                  <ResponsiveContainer width="100%" height="100%">
                    <ComposedChart data={combinedChartData}>
                      <CartesianGrid strokeDasharray="3 3" vertical={false} stroke="#e5e7eb" />
                      <XAxis dataKey="month" stroke="#6b7280" fontSize={12} />
                      <YAxis stroke="#6b7280" fontSize={12} />
                      <Tooltip contentStyle={{ borderRadius: '8px', border: 'none', boxShadow: '0 4px 12px rgba(0,0,0,0.1)' }} />
                      <Legend verticalAlign="top" height={36}/>
                      <Line type="monotone" name="歷史實際用量" dataKey="實際用量" stroke="#94a3b8" strokeWidth={3} dot={{ r: 4 }} activeDot={{ r: 6 }} />
                      <Line type="monotone" name="AI 預測用量" dataKey="預測用量" stroke="#8b5cf6" strokeWidth={3} strokeDasharray="5 5" dot={{ r: 4, fill: '#8b5cf6' }} activeDot={{ r: 6 }} />
                    </ComposedChart>
                  </ResponsiveContainer>
                </div>

                {/* 預測報表 Cards */}
                <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                  {forecastData.map((data, idx) => (
                    <div key={idx} className="bg-gradient-to-br from-indigo-50 to-purple-50 border border-indigo-100 rounded-xl p-5 relative overflow-hidden">
                      <div className="absolute top-0 right-0 p-3 opacity-10">
                        <Package className="w-16 h-16" />
                      </div>
                      <h4 className="text-indigo-900 font-semibold mb-4">{data.month} 預測</h4>
                      <div className="space-y-3">
                        <div className="flex justify-between items-center">
                          <span className="text-indigo-700/80 text-sm">基礎模型預測</span>
                          <span className="font-medium text-indigo-900">{data.預測用量} {currentItemData.unit}</span>
                        </div>
                        <div className="w-full bg-indigo-200/50 h-px"></div>
                        <div className="flex justify-between items-center">
                          <span className="font-bold text-indigo-900">建議採購量 <span className="text-xs font-normal opacity-70">(含10%安全庫存)</span></span>
                          <span className="text-2xl font-bold text-indigo-600">{data.建議採購量}</span>
                        </div>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          )}

          {/* TAB 4: NLP Chat (自然語言) */}
          {activeTab === 'nlp' && (
            <div className="h-full flex flex-col max-w-4xl mx-auto animate-in fade-in slide-in-from-bottom-4 duration-500">
              <div className="bg-white rounded-xl border border-gray-200 shadow-sm flex flex-col h-full overflow-hidden">
                <div className="bg-slate-50 border-b border-gray-200 p-4 flex items-center gap-3">
                  <div className="w-10 h-10 bg-gradient-to-br from-blue-500 to-indigo-600 rounded-full flex items-center justify-center text-white">
                    <Sparkles className="w-5 h-5" />
                  </div>
                  <div>
                    <h3 className="font-bold text-slate-800">數據查詢小助手</h3>
                    <p className="text-xs text-slate-500">降低使用門檻，直接用問的產出報告</p>
                  </div>
                </div>
                
                <div className="flex-1 overflow-y-auto p-6 space-y-6 bg-slate-50/50">
                  {chatMessages.map((msg, idx) => (
                    <div key={idx} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                      <div className={`max-w-[80%] rounded-2xl px-5 py-3.5 shadow-sm text-sm leading-relaxed ${
                        msg.role === 'user' 
                          ? 'bg-blue-600 text-white rounded-tr-sm' 
                          : 'bg-white border border-gray-100 text-gray-700 rounded-tl-sm'
                      }`}>
                        {msg.content.split('\n').map((line, i) => (
                          <React.Fragment key={i}>
                            {line.includes('**') ? (
                              <span dangerouslySetInnerHTML={{ __html: line.replace(/\*\*(.*?)\*\*/g, '<strong class="text-blue-600 text-base">$1</strong>') }} />
                            ) : line}
                            <br/>
                          </React.Fragment>
                        ))}
                      </div>
                    </div>
                  ))}
                </div>

                <div className="p-4 bg-white border-t border-gray-200">
                  <form onSubmit={handleChatSubmit} className="relative flex items-center">
                    <input
                      type="text"
                      className="w-full bg-gray-50 border border-gray-300 rounded-full pl-5 pr-14 py-3 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition"
                      placeholder="試著問：下季衛生紙建議採購量？ 或是 今年的異常狀況？"
                      value={chatInput}
                      onChange={(e) => setChatInput(e.target.value)}
                    />
                    <button 
                      type="submit"
                      disabled={!chatInput.trim()}
                      className="absolute right-2 p-2 bg-blue-600 text-white rounded-full hover:bg-blue-700 disabled:bg-gray-300 transition"
                    >
                      <Send className="w-4 h-4" />
                    </button>
                  </form>
                  <div className="flex gap-2 mt-3 px-2">
                    <span className="text-xs text-gray-400">快捷問題：</span>
                    <button onClick={() => setChatInput('下季擦手紙建議採購量？')} className="text-xs bg-gray-100 hover:bg-gray-200 text-gray-600 px-2 py-1 rounded transition">下季擦手紙建議採購量？</button>
                    <button onClick={() => setChatInput('幫我找出浪費異常')} className="text-xs bg-gray-100 hover:bg-gray-200 text-gray-600 px-2 py-1 rounded transition">幫我找出浪費異常</button>
                  </div>
                </div>
              </div>
            </div>
          )}

        </div>
      </main>
    </div>
  );
}

// 側邊欄導航項目元件
const NavItem = ({ icon, label, active, onClick, badge }) => (
  <button 
    onClick={onClick}
    className={`w-full flex items-center justify-between px-4 py-3 rounded-xl transition-all duration-200 ${
      active 
        ? 'bg-blue-600/20 text-blue-400 border border-blue-500/30' 
        : 'text-slate-400 hover:bg-slate-800 hover:text-slate-200'
    }`}
  >
    <div className="flex items-center gap-3">
      {React.cloneElement(icon, { className: 'w-5 h-5' })}
      <span className="font-medium text-sm">{label}</span>
    </div>
    {badge > 0 && (
      <span className="bg-red-500 text-white text-[10px] font-bold px-2 py-0.5 rounded-full">
        {badge}
      </span>
    )}
  </button>
);

// 數據卡片元件
const MetricCard = ({ title, value, subtitle, icon, alert }) => (
  <div className="bg-white p-5 rounded-xl border border-gray-100 shadow-sm flex items-start justify-between">
    <div>
      <p className="text-sm font-medium text-gray-500 mb-1">{title}</p>
      <h4 className={`text-2xl font-bold ${alert ? 'text-red-600' : 'text-gray-800'}`}>{value}</h4>
      {subtitle && <p className="text-xs text-gray-400 mt-1">{subtitle}</p>}
    </div>
    <div className={`p-3 rounded-lg ${alert ? 'bg-red-50' : 'bg-gray-50'}`}>
      {icon}
    </div>
  </div>
);
