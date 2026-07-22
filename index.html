<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>মেডিক্যাল ল্যাব ম্যানেজমেন্ট</title>
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&display=swap');
        
        :root {
            --primary: #0d9488;
            --primary-dark: #0f766e;
            --primary-light: #ccfbf1;
            --danger: #ef4444;
            --warning: #f59e0b;
            --success: #10b981;
            --bg: #f0fdfa;
            --card: #ffffff;
            --text: #134e4a;
            --text-light: #5eead4;
            --border: #99f6e4;
        }
        
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Hind Siliguri', sans-serif; }
        
        body { background: var(--bg); color: var(--text); min-height: 100vh; }
        
        .container { max-width: 1200px; margin: 0 auto; padding: 20px; }
        
        .header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 30px;
            border-radius: 20px;
            margin-bottom: 25px;
            box-shadow: 0 10px 40px rgba(13, 148, 136, 0.2);
            position: relative;
            overflow: hidden;
        }
        .header::before {
            content: '';
            position: absolute;
            top: -50%; right: -10%;
            width: 300px; height: 300px;
            background: rgba(255,255,255,0.05);
            border-radius: 50%;
        }
        .header h1 { font-size: 2.2rem; font-weight: 700; }
        .header p { opacity: 0.9; margin-top: 5px; font-size: 1.1rem; }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 25px;
        }
        .stat-card {
            background: var(--card);
            padding: 20px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(13, 148, 136, 0.08);
            border: 1px solid var(--border);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .stat-card:hover { transform: translateY(-3px); box-shadow: 0 8px 30px rgba(13, 148, 136, 0.15); }
        .stat-card .icon { font-size: 2rem; margin-bottom: 8px; }
        .stat-card .number { font-size: 2rem; font-weight: 700; color: var(--primary); }
        .stat-card .label { color: #6b7280; font-size: 0.95rem; }
        
        .action-bar {
            display: flex;
            gap: 15px;
            margin-bottom: 25px;
            flex-wrap: wrap;
            align-items: center;
        }
        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }
        .btn-primary {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            box-shadow: 0 4px 15px rgba(13, 148, 136, 0.3);
        }
        .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(13, 148, 136, 0.4); }
        .btn-danger { background: var(--danger); color: white; }
        .btn-success { background: var(--success); color: white; }
        .btn-secondary { background: #e5e7eb; color: #374151; }
        
        .filter-section {
            background: var(--card);
            padding: 20px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(13, 148, 136, 0.08);
            margin-bottom: 25px;
            border: 1px solid var(--border);
        }
        .filter-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            align-items: end;
        }
        .form-group label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            color: var(--text);
            font-size: 0.9rem;
        }
        .form-group input, .form-group select {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid var(--border);
            border-radius: 10px;
            font-size: 1rem;
            transition: border-color 0.3s, box-shadow 0.3s;
            background: var(--bg);
        }
        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(13, 148, 136, 0.1);
        }
        
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            backdrop-filter: blur(5px);
        }
        .modal-overlay.active { display: flex; }
        .modal {
            background: var(--card);
            border-radius: 20px;
            padding: 30px;
            width: 90%;
            max-width: 500px;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
            animation: modalSlide 0.3s ease;
        }
        @keyframes modalSlide {
            from { opacity: 0; transform: translateY(-30px) scale(0.95); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        .modal-header h2 { color: var(--primary); font-size: 1.5rem; }
        .close-btn {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: #9ca3af;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        .close-btn:hover { background: #f3f4f6; color: var(--danger); }
        .form-row { margin-bottom: 15px; }
        .form-row label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            color: var(--text);
        }
        .form-row input, .form-row select, .form-row textarea {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid var(--border);
            border-radius: 10px;
            font-size: 1rem;
            transition: all 0.3s;
            background: var(--bg);
        }
        .form-row input:focus, .form-row select:focus, .form-row textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(13, 148, 136, 0.1);
        }
        .form-row textarea { resize: vertical; min-height: 80px; }
        .modal-actions { display: flex; gap: 10px; justify-content: flex-end; margin-top: 20px; }
        
        .table-container {
            background: var(--card);
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(13, 148, 136, 0.08);
            overflow: hidden;
            border: 1px solid var(--border);
        }
        .table-header {
            padding: 20px;
            background: linear-gradient(135deg, var(--primary-light) 0%, #e0f2fe 100%);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .table-header h3 { color: var(--primary-dark); font-size: 1.2rem; }
        table { width: 100%; border-collapse: collapse; }
        thead { background: var(--bg); }
        th {
            padding: 15px;
            text-align: left;
            font-weight: 700;
            color: var(--primary-dark);
            border-bottom: 2px solid var(--border);
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        td {
            padding: 15px;
            border-bottom: 1px solid var(--border);
            color: #374151;
        }
        tbody tr { transition: background 0.2s; }
        tbody tr:hover { background: rgba(13, 148, 136, 0.03); }
        .status-badge {
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            display: inline-block;
        }
        .status-pending { background: #fef3c7; color: #92400e; }
        .status-progress { background: #dbeafe; color: #1e40af; }
        .status-complete { background: #d1fae5; color: #065f46; }
        .action-btns { display: flex; gap: 5px; }
        .action-btns button {
            padding: 6px 12px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: all 0.2s;
        }
        .btn-edit { background: #dbeafe; color: #1e40af; }
        .btn-edit:hover { background: #bfdbfe; }
        .btn-delete { background: #fee2e2; color: #991b1b; }
        .btn-delete:hover { background: #fecaca; }
        .btn-view { background: #d1fae5; color: #065f46; }
        .btn-view:hover { background: #a7f3d0; }
        
        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: #9ca3af;
        }
        .empty-state .icon { font-size: 4rem; margin-bottom: 15px; }
        .empty-state h3 { color: #6b7280; margin-bottom: 8px; }
        
        .toast-container {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 2000;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .toast {
            padding: 15px 20px;
            border-radius: 12px;
            color: white;
            font-weight: 600;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            animation: toastSlide 0.4s ease;
            display: flex;
            align-items: center;
            gap: 10px;
            min-width: 280px;
        }
        @keyframes toastSlide {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        .toast-success { background: linear-gradient(135deg, #10b981, #059669); }
        .toast-error { background: linear-gradient(135deg, #ef4444, #dc2626); }
        .toast-info { background: linear-gradient(135deg, #3b82f6, #2563eb); }
        
        .date-range-display {
            background: var(--primary-light);
            padding: 8px 16px;
            border-radius: 8px;
            font-weight: 600;
            color: var(--primary-dark);
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .header h1 { font-size: 1.5rem; }
            .stats-grid { grid-template-columns: 1fr 1fr; }
            th, td { padding: 10px; font-size: 0.9rem; }
            .action-btns { flex-direction: column; }
        }
        
        @media print {
            .header, .action-bar, .filter-section, .action-btns, .btn { display: none !important; }
            .table-container { box-shadow: none; border: 1px solid #000; }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🏥 মেডিক্যাল ল্যাব ম্যানেজমেন্ট</h1>
            <p>রোগী ও টেস্ট ব্যবস্থাপনা সিস্টেম</p>
        </div>
        
        <div class="stats-grid">
            <div class="stat-card">
                <div class="icon">👥</div>
                <div class="number" id="totalPatients">0</div>
                <div class="label">মোট রোগী</div>
            </div>
            <div class="stat-card">
                <div class="icon">🧪</div>
                <div class="number" id="totalTests">0</div>
                <div class="label">মোট টেস্ট</div>
            </div>
            <div class="stat-card">
                <div class="icon">⏳</div>
                <div class="number" id="pendingTests">0</div>
                <div class="label">অপেক্ষমাণ</div>
            </div>
            <div class="stat-card">
                <div class="icon">✅</div>
                <div class="number" id="completedTests">0</div>
                <div class="label">সম্পন্ন</div>
            </div>
        </div>
        
        <div class="action-bar">
            <button class="btn btn-primary" onclick="openModal()">
                <span>➕</span> নতুন রোগী যোগ করুন
            </button>
            <button class="btn btn-secondary" onclick="exportToCSV()">
                <span>📥</span> CSV ডাউনলোড
            </button>
            <button class="btn btn-secondary" onclick="window.print()">
                <span>🖨️</span> প্রিন্ট
            </button>
            <button class="btn btn-danger" onclick="clearAllData()">
                <span>🗑️</span> সব ডাটা মুছুন
            </button>
        </div>
        
        <div class="filter-section">
            <div class="filter-grid">
                <div class="form-group">
                    <label>🔍 রোগীর নামে খুঁজুন</label>
                    <input type="text" id="searchName" placeholder="রোগীর নাম লিখুন..." oninput="applyFilters()">
                </div>
                <div class="form-group">
                    <label>📱 মোবাইল নম্বরে খুঁজুন</label>
                    <input type="text" id="searchMobile" placeholder="মোবাইল নম্বর..." oninput="applyFilters()">
                </div>
                <div class="form-group">
                    <label>🧪 টেস্টের নামে খুঁজুন</label>
                    <input type="text" id="searchTest" placeholder="টেস্টের নাম..." oninput="applyFilters()">
                </div>
                <div class="form-group">
                    <label>📅 শুরুর তারিখ</label>
                    <input type="date" id="filterDateFrom" onchange="applyFilters()">
                </div>
                <div class="form-group">
                    <label>📅 শেষ তারিখ</label>
                    <input type="date" id="filterDateTo" onchange="applyFilters()">
                </div>
                <div class="form-group">
                    <label>📊 স্ট্যাটাস</label>
                    <select id="filterStatus" onchange="applyFilters()">
                        <option value="">সব স্ট্যাটাস</option>
                        <option value="pending">⏳ অপেক্ষমাণ</option>
                        <option value="progress">🔄 প্রক্রিয়াধীন</option>
                        <option value="complete">✅ সম্পন্ন</option>
                    </select>
                </div>
                <div class="form-group">
                    <button class="btn btn-secondary" onclick="resetFilters()" style="width:100%">
                        <span>🔄</span> ফিল্টার রিসেট
                    </button>
                </div>
            </div>
            <div style="margin-top: 15px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
                <span class="date-range-display" id="dateRangeDisplay">📅 সব তারিখ</span>
                <span style="color: #6b7280; font-size: 0.9rem;">মোট ফলাফল: <strong id="resultCount">0</strong> টি</span>
            </div>
        </div>
        
        <div class="table-container">
            <div class="table-header">
                <h3>📋 রোগী ও টেস্টের তালিকা</h3>
                <span id="tableInfo" style="color: #6b7280; font-size: 0.9rem;"></span>
            </div>
            <div id="tableContent">
                <div class="empty-state">
                    <div class="icon">🏥</div>
                    <h3>কোনো রোগীর তথ্য নেই</h3>
                    <p>নতুন রোগী যোগ করতে উপরের বাটনে ক্লিক করুন</p>
                </div>
            </div>
        </div>
    </div>
    
    <div class="modal-overlay" id="modal">
        <div class="modal">
            <div class="modal-header">
                <h2 id="modalTitle">📝 নতুন রোগী যোগ করুন</h2>
                <button class="close-btn" onclick="closeModal()">&times;</button>
            </div>
            <form id="patientForm" onsubmit="savePatient(event)">
                <input type="hidden" id="editId">
                <div class="form-row">
                    <label>👤 রোগীর নাম *</label>
                    <input type="text" id="patientName" required placeholder="রোগীর পূর্ণ নাম">
                </div>
                <div class="form-row">
                    <label>📱 মোবাইল নম্বর *</label>
                    <input type="tel" id="patientMobile" required placeholder="01XXXXXXXXX" pattern="[0-9]{11}">
                </div>
                <div class="form-row">
                    <label>🧪 টেস্টের নাম *</label>
                    <input type="text" id="testName" required placeholder="যেমন: ব্লাড টেস্ট, ইউরিন টেস্ট">
                </div>
                <div class="form-row">
                    <label>📅 টেস্টের তারিখ *</label>
                    <input type="date" id="testDate" required>
                </div>
                <div class="form-row">
                    <label>📊 স্ট্যাটাস</label>
                    <select id="testStatus">
                        <option value="pending">⏳ অপেক্ষমাণ</option>
                        <option value="progress">🔄 প্রক্রিয়াধীন</option>
                        <option value="complete">✅ সম্পন্ন</option>
                    </select>
                </div>
                <div class="form-row">
                    <label>📝 মন্তব্য</label>
                    <textarea id="testNotes" placeholder="অতিরিক্ত তথ্য (ঐচ্ছিক)"></textarea>
                </div>
                <div class="modal-actions">
                    <button type="button" class="btn btn-secondary" onclick="closeModal()">❌ বাতিল</button>
                    <button type="submit" class="btn btn-primary">💾 সংরক্ষণ করুন</button>
                </div>
            </form>
        </div>
    </div>
    
    <div class="modal-overlay" id="viewModal">
        <div class="modal">
            <div class="modal-header">
                <h2>👁️ রোগীর বিস্তারিত তথ্য</h2>
                <button class="close-btn" onclick="closeViewModal()">&times;</button>
            </div>
            <div id="viewContent" style="line-height: 2;"></div>
            <div class="modal-actions">
                <button class="btn btn-secondary" onclick="closeViewModal()">ঠিক আছে</button>
            </div>
        </div>
    </div>
    
    <div class="toast-container" id="toastContainer"></div>
    
    <script>
        const STORAGE_KEY = 'medical_lab_patients';
        let patients = [];
        let editingId = null;
        
        document.addEventListener('DOMContentLoaded', function() {
            loadData();
            document.getElementById('testDate').valueAsDate = new Date();
            renderTable();
            updateStats();
        });
        
        function loadData() {
            try {
                const stored = localStorage.getItem(STORAGE_KEY);
                if (stored) patients = JSON.parse(stored);
            } catch (e) { patients = []; }
        }
        
        function saveData() {
            try { localStorage.setItem(STORAGE_KEY, JSON.stringify(patients)); }
            catch (e) { showToast('ডাটা সংরক্ষণে সমস্যা!', 'error'); }
        }
        
        function openModal(editId = null) {
            editingId = editId;
            const modal = document.getElementById('modal');
            const title = document.getElementById('modalTitle');
            if (editId) {
                const patient = patients.find(p => p.id === editId);
                if (patient) {
                    title.textContent = '✏️ রোগীর তথ্য সম্পাদনা';
                    document.getElementById('editId').value = patient.id;
                    document.getElementById('patientName').value = patient.name;
                    document.getElementById('patientMobile').value = patient.mobile;
                    document.getElementById('testName').value = patient.testName;
                    document.getElementById('testDate').value = patient.testDate;
                    document.getElementById('testStatus').value = patient.status;
                    document.getElementById('testNotes').value = patient.notes || '';
                }
            } else {
                title.textContent = '📝 নতুন রোগী যোগ করুন';
                document.getElementById('patientForm').reset();
                document.getElementById('editId').value = '';
                document.getElementById('testDate').valueAsDate = new Date();
            }
            modal.classList.add('active');
        }
        
        function closeModal() { document.getElementById('modal').classList.remove('active'); editingId = null; }
        function closeViewModal() { document.getElementById('viewModal').classList.remove('active'); }
        
        function savePatient(e) {
            e.preventDefault();
            const name = document.getElementById('patientName').value.trim();
            const mobile = document.getElementById('patientMobile').value.trim();
            const testName = document.getElementById('testName').value.trim();
            const testDate = document.getElementById('testDate').value;
            const status = document.getElementById('testStatus').value;
            const notes = document.getElementById('testNotes').value.trim();
            
            if (!name || !mobile || !testName || !testDate) {
                showToast('সব প্রয়োজনীয় তথ্য পূরণ করুন!', 'error');
                return;
            }
            
            if (editingId) {
                const index = patients.findIndex(p => p.id === editingId);
                if (index !== -1) {
                    patients[index] = { ...patients[index], name, mobile, testName, testDate, status, notes, updatedAt: new Date().toISOString() };
                    showToast('রোগীর তথ্য আপডেট হয়েছে!', 'success');
                }
            } else {
                patients.push({ id: Date.now().toString(), name, mobile, testName, testDate, status, notes, createdAt: new Date().toISOString(), updatedAt: new Date().toISOString() });
                showToast('নতুন রোগী যোগ হয়েছে!', 'success');
            }
            saveData(); closeModal(); renderTable(); updateStats(); applyFilters();
        }
        
        function deletePatient(id) {
            if (confirm('আপনি কি নিশ্চিত যে এই রোগীর তথ্য মুছে ফেলতে চান?')) {
                patients = patients.filter(p => p.id !== id);
                saveData(); renderTable(); updateStats(); applyFilters();
                showToast('রোগীর তথ্য মুছে ফেলা হয়েছে!', 'success');
            }
        }
        
        function viewPatient(id) {
            const patient = patients.find(p => p.id === id);
            if (!patient) return;
            const statusMap = { 'pending': '⏳ অপেক্ষমাণ', 'progress': '🔄 প্রক্রিয়াধীন', 'complete': '✅ সম্পন্ন' };
            const statusClass = { 'pending': 'status-pending', 'progress': 'status-progress', 'complete': 'status-complete' };
            document.getElementById('viewContent').innerHTML = `
                <p><strong>👤 নাম:</strong> ${patient.name}</p>
                <p><strong>📱 মোবাইল:</strong> ${patient.mobile}</p>
                <p><strong>🧪 টেস্ট:</strong> ${patient.testName}</p>
                <p><strong>📅 তারিখ:</strong> ${formatDate(patient.testDate)}</p>
                <p><strong>📊 স্ট্যাটাস:</strong> <span class="status-badge ${statusClass[patient.status]}">${statusMap[patient.status]}</span></p>
                ${patient.notes ? `<p><strong>📝 মন্তব্য:</strong> ${patient.notes}</p>` : ''}
                <p><strong>🕐 যোগ করার সময়:</strong> ${formatDateTime(patient.createdAt)}</p>
            `;
            document.getElementById('viewModal').classList.add('active');
        }
        
        function applyFilters() {
            const searchName = document.getElementById('searchName').value.toLowerCase();
            const searchMobile = document.getElementById('searchMobile').value.toLowerCase();
            const searchTest = document.getElementById('searchTest').value.toLowerCase();
            const dateFrom = document.getElementById('filterDateFrom').value;
            const dateTo = document.getElementById('filterDateTo').value;
            const status = document.getElementById('filterStatus').value;
            
            let filtered = patients.filter(p => {
                const matchName = !searchName || p.name.toLowerCase().includes(searchName);
                const matchMobile = !searchMobile || p.mobile.includes(searchMobile);
                const matchTest = !searchTest || p.testName.toLowerCase().includes(searchTest);
                const matchStatus = !status || p.status === status;
                let matchDate = true;
                if (dateFrom && p.testDate < dateFrom) matchDate = false;
                if (dateTo && p.testDate > dateTo) matchDate = false;
                return matchName && matchMobile && matchTest && matchStatus && matchDate;
            });
            
            const rangeDisplay = document.getElementById('dateRangeDisplay');
            if (dateFrom && dateTo) rangeDisplay.textContent = `📅 ${formatDate(dateFrom)} থেকে ${formatDate(dateTo)}`;
            else if (dateFrom) rangeDisplay.textContent = `📅 ${formatDate(dateFrom)} থেকে`;
            else if (dateTo) rangeDisplay.textContent = `📅 শেষ ${formatDate(dateTo)} পর্যন্ত`;
            else rangeDisplay.textContent = '📅 সব তারিখ';
            
            document.getElementById('resultCount').textContent = filtered.length;
            renderTable(filtered);
        }
        
        function resetFilters() {
            document.getElementById('searchName').value = '';
            document.getElementById('searchMobile').value = '';
            document.getElementById('searchTest').value = '';
            document.getElementById('filterDateFrom').value = '';
            document.getElementById('filterDateTo').value = '';
            document.getElementById('filterStatus').value = '';
            applyFilters();
            showToast('ফিল্টার রিসেট হয়েছে!', 'info');
        }
        
        function renderTable(data = patients) {
            const container = document.getElementById('tableContent');
            if (data.length === 0) {
                container.innerHTML = `<div class="empty-state"><div class="icon">🔍</div><h3>কোনো ফলাফল পাওয়া যায়নি</h3><p>আপনার ফিল্টার পরিবর্তন করুন অথবা নতুন রোগী যোগ করুন</p></div>`;
                return;
            }
            const statusMap = { 'pending': '⏳ অপেক্ষমাণ', 'progress': '🔄 প্রক্রিয়াধীন', 'complete': '✅ সম্পন্ন' };
            const statusClass = { 'pending': 'status-pending', 'progress': 'status-progress', 'complete': 'status-complete' };
            const sortedData = [...data].sort((a, b) => new Date(b.testDate) - new Date(a.testDate));
            let html = `<table><thead><tr><th>#</th><th>👤 রোগীর নাম</th><th>📱 মোবাইল</th><th>🧪 টেস্ট</th><th>📅 তারিখ</th><th>📊 স্ট্যাটাস</th><th>⚡ অ্যাকশন</th></tr></thead><tbody>`;
            sortedData.forEach((p, index) => {
                html += `<tr><td>${index + 1}</td><td><strong>${escapeHtml(p.name)}</strong></td><td>${p.mobile}</td><td>${escapeHtml(p.testName)}</td><td>${formatDate(p.testDate)}</td><td><span class="status-badge ${statusClass[p.status]}">${statusMap[p.status]}</span></td><td><div class="action-btns"><button class="btn-view" onclick="viewPatient('${p.id}')" title="দেখুন">👁️</button><button class="btn-edit" onclick="openModal('${p.id}')" title="সম্পাদনা">✏️</button><button class="btn-delete" onclick="deletePatient('${p.id}')" title="মুছুন">🗑️</button></div></td></tr>`;
            });
            html += '</tbody></table>';
            container.innerHTML = html;
            document.getElementById('tableInfo').textContent = `মোট ${data.length} টি রেকর্ড`;
        }
        
        function updateStats() {
            document.getElementById('totalPatients').textContent = patients.length;
            document.getElementById('totalTests').textContent = patients.length;
            document.getElementById('pendingTests').textContent = patients.filter(p => p.status === 'pending').length;
            document.getElementById('completedTests').textContent = patients.filter(p => p.status === 'complete').length;
        }
        
        function exportToCSV() {
            if (patients.length === 0) { showToast('এক্সপোর্ট করার মতো কোনো ডাটা নেই!', 'error'); return; }
            const statusMap = { 'pending': 'অপেক্ষমাণ', 'progress': 'প্রক্রিয়াধীন', 'complete': 'সম্পন্ন' };
            let csv = '\\uFEFFক্রম,রোগীর নাম,মোবাইল,টেস্টের নাম,টেস্টের তারিখ,স্ট্যাটাস,মন্তব্য\\n';
            patients.forEach((p, index) => { csv += `${index + 1},"${p.name}","${p.mobile}","${p.testName}","${formatDate(p.testDate)}","${statusMap[p.status]}","${p.notes || ''}"\\n`; });
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const link = document.createElement('a');
            link.href = URL.createObjectURL(blob);
            link.download = `medical_lab_patients_${new Date().toISOString().split('T')[0]}.csv`;
            link.click();
            showToast('CSV ফাইল ডাউনলোড হয়েছে!', 'success');
        }
        
        function clearAllData() {
            if (patients.length === 0) { showToast('মুছার মতো কোনো ডাটা নেই!', 'error'); return; }
            if (confirm('⚠️ সতর্কতা! আপনি কি নিশ্চিত যে সব রোগীর তথ্য মুছে ফেলতে চান?')) {
                if (confirm('দয়া করে আবার নিশ্চিত করুন - সব ডাটা মুছে ফেলতে চান?')) {
                    patients = []; saveData(); renderTable(); updateStats(); resetFilters();
                    showToast('সব ডাটা মুছে ফেলা হয়েছে!', 'success');
                }
            }
        }
        
        function formatDate(dateStr) {
            if (!dateStr) return '-';
            const date = new Date(dateStr);
            const options = { year: 'numeric', month: 'long', day: 'numeric' };
            return date.toLocaleDateString('bn-BD', options);
        }
        
        function formatDateTime(isoStr) {
            if (!isoStr) return '-';
            return new Date(isoStr).toLocaleString('bn-BD');
        }
        
        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }
        
        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            toast.className = `toast toast-${type}`;
            const icons = { 'success': '✅', 'error': '❌', 'info': 'ℹ️' };
            toast.innerHTML = `<span>${icons[type]}</span> ${message}`;
            container.appendChild(toast);
            setTimeout(() => { toast.style.animation = 'toastSlide 0.4s ease reverse'; setTimeout(() => toast.remove(), 400); }, 3000);
        }
        
        document.getElementById('modal').addEventListener('click', function(e) { if (e.target === this) closeModal(); });
        document.getElementById('viewModal').addEventListener('click', function(e) { if (e.target === this) closeViewModal(); });
        document.addEventListener('keydown', function(e) { if (e.key === 'Escape') { closeModal(); closeViewModal(); } });
    </script>
</body>
</html>
