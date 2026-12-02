---
title: "It took all of us to keep Dorothy in school"
date: 2026-12-02
tags: ["community-works", "education-works"]
summary: "How a whole community, in the spirit of Ubuntu, kept Dorothy in school."
image: "images/stories/01-dorothy-family.jpg"
---

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KenyaWorks Library System | Daily & Monthly Reports</title>
    <style>
        :root {
            --background: white;
            --header: #808000;
            --font-color: #009fc0;
            --font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            --color: rgb(13, 65, 199);
            --section-bg: #f8f9fa;
            --border-color: #dee2e6;
            --button-primary: #28a745;
            --button-danger: #dc3545;
            --button-warning: #ffc107;
            --button-info: #17a2b8;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background-color: var(--background);
            margin: 0;
            font-family: var(--font-family);
            color: #333;
            line-height: 1.6;
        }
        
        header {
            background: var(--color);
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        nav {
            display: flex;
            align-items: center;
            justify-content: space-around;
        }
        
        nav ul {
            list-style: none;
            display: flex;
        }
        
        nav ul li {
            margin-left: 15px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: var(--background);
            font-weight: bold;
            font-family: var(--font-family);
            font-size: 16px;
            padding: 5px 10px;
            border-radius: 4px;
            transition: all 0.3s ease;
        }
        
        nav ul li a:hover, nav ul li a.active {
            color: rgb(33, 231, 33);
            background-color: rgba(255, 255, 255, 0.2);
        }
        
        .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo h2 {
            margin-left: 8px;
            color: var(--background);
        }
        
        main {
            padding: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .section {
            display: none;
            background-color: var(--section-bg);
            border-radius: 8px;
            padding: 20px;
            margin-top: 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }
        
        .section.active {
            display: block;
            margin:0 auto;
        }
        
        h1, h2, h3 {
            color: var(--header);
            margin-bottom: 15px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        input, select {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border-color);
            border-radius: 4px;
            font-size: 16px;
        }
        
        button {
            padding: 10px 15px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            transition: background-color 0.3s ease;
        }
        
        .btn-primary {
            background-color: var(--button-primary);
            color: white;
        }
        
        .btn-danger {
            background-color: var(--button-danger);
            color: white;
        }
        
        .btn-warning {
            background-color: var(--button-warning);
            color: black;
        }
        
        .btn-info {
            background-color: var(--button-info);
            color: white;
        }
        
        .tabs {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--border-color);
        }
        
        .tab {
            padding: 10px 20px;
            cursor: pointer;
            border-bottom: 3px solid transparent;
        }
        
        .tab.active {
            border-bottom: 3px solid var(--header);
            font-weight: bold;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }
        
        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid var(--border-color);
        }
        
        th {
            background-color: rgba(128, 128, 0, 0.1);
            font-weight: bold;
        }
        
        tr:hover {
            background-color: rgba(0, 0, 0, 0.02);
        }
        
        .status-badge {
            display: inline-block;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }
        
        .status-in {
            background-color: #d4edda;
            color: #155724;
        }
        
        .status-out {
            background-color: #f8d7da;
            color: #721c24;
        }
        
        .search-box {
            margin-bottom: 20px;
            display: flex;
        }
        
        .search-box input {
            flex-grow: 1;
            margin-right: 10px;
        }
        
        .stats {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .stat-card {
            background-color: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            text-align: center;
            flex: 1;
            margin: 0 10px;
        }
        
        .stat-card:first-child {
            margin-left: 0;
        }
        
        .stat-card:last-child {
            margin-right: 0;
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: bold;
            color: var(--header);
        }
        
        .date-filter {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .report-type {
            display: flex;
            align-items: center;
            gap: 15px;
            background: #fff;
            padding: 8px 15px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
        }
        
        .report-type label {
            margin-bottom: 0;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            cursor: pointer;
        }
        
        .date-filter label {
            margin-right: 10px;
            margin-bottom: 0;
        }
        
        .no-data {
            text-align: center;
            padding: 20px;
            color: #6c757d;
        }
        
        .alert {
            padding: 10px 15px;
            border-radius: 4px;
            margin-bottom: 15px;
        }
        
        .alert-success {
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        
        .alert-danger {
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        
        /* Modal Styles */
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            overflow: auto;
            background-color: rgba(0,0,0,0.5);
        }
        
        .modal-content {
            background-color: #fefefe;
            margin: 5% auto;
            padding: 25px;
            border-radius: 12px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            animation: slideDown 0.3s ease;
        }
        
        @keyframes slideDown {
            from {
                transform: translateY(-50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
        }
        
        .modal-header h3 {
            margin-bottom: 0;
        }
        
        .close-modal {
            font-size: 28px;
            font-weight: bold;
            cursor: pointer;
            color: #aaa;
        }
        
        .close-modal:hover {
            color: #000;
        }
        
        .action-buttons {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }
        
        .btn-sm {
            padding: 5px 12px;
            font-size: 13px;
        }
        
        .search-manage {
            margin-bottom: 20px;
        }
        
        .table-responsive {
            overflow-x: auto;
        }
        
        .sub-header {
            margin: 10px 0 5px;
            font-size: 1.2rem;
            color: var(--header);
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="logo">
                <img src="KW LOGO.png" alt="kenyaworks" style="width: 80px;height: auto;background-color: transparent;">
                <h2>KenyaWorks Library</h2>
            </div>
            <nav>
                <ul>
                    <li><a href="#" class="nav-link active" data-section="home">Home</a></li>
                    <li><a href="#" class="nav-link" data-section="register">Register</a></li>
                    <li><a href="#" class="nav-link" data-section="checkinout">Check In/Out</a></li>
                    <li><a href="#" class="nav-link" data-section="report">Reports</a></li>
                    <li><a href="#" class="nav-link" data-section="manage">Manage Visitors</a></li>
                </ul>
            </nav>
        </div>
    </header>
    
    <main>
        <!-- Home Section -->
        <section id="home" class="section active">
            <h1>Library Status</h1>
            <div class="stats">
                <div class="stat-card">
                    <div class="stat-number" id="total-present">0</div>
                    <div>Total Present</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="children-present">0</div>
                    <div>Children Present</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="adults-present">0</div>
                    <div>Adults Present</div>
                </div>
            </div>
            <h2>Currently In Library</h2>
            <div id="current-visitors">
                <div class="no-data">No visitors currently in the library</div>
            </div>
        </section>
        
        <!-- Register Section -->
        <section id="register" class="section">
            <h1>Register New Visitor</h1>
            <div class="tabs">
                <div class="tab active" data-tab="adult">Adult Registration</div>
                <div class="tab" data-tab="child">Child Registration</div>
            </div>
            <div id="adult-form" class="tab-content active">
                <form id="adult-registration-form">
                    <div class="form-group">
                        <label for="adult-name">Full Name</label>
                        <input type="text" id="adult-name" required>
                    </div>
                    <div class="form-group">
                        <label for="adult-organization">Organization/Institution</label>
                        <input type="text" id="adult-organization" required>
                    </div>
                    <div class="form-group">
                        <label for="adult-phone">Phone Number</label>
                        <input type="tel" id="adult-phone" required>
                    </div>
                    <button type="submit" class="btn-primary">Register Adult</button>
                </form>
            </div>
            <div id="child-form" class="tab-content">
                <form id="child-registration-form">
                    <div class="form-group">
                        <label for="child-name">Full Name</label>
                        <input type="text" id="child-name" required>
                    </div>
                    <div class="form-group">
                        <label for="child-institution">Institution</label>
                        <input type="text" id="child-institution" required>
                    </div>
                    <button type="submit" class="btn-primary">Register Child</button>
                </form>
            </div>
        </section>
        
        <!-- Check In/Out Section -->
        <section id="checkinout" class="section">
            <h1>Check In/Out</h1>
            <div class="search-box">
                <input type="text" id="search-visitor" placeholder="Search by name...">
                <button id="search-btn" class="btn-primary">Search</button>
            </div>
            <div id="search-results">
                <div class="no-data">Search for a visitor to check in or out</div>
            </div>
        </section>
        
        <!-- Reports Section (Daily & Monthly) -->
        <section id="report" class="section">
            <h1>Library Reports</h1>
            
            <div class="date-filter">
                <div class="report-type">
                    <label>
                        <input type="radio" name="reportType" value="daily" checked> Daily Report
                    </label>
                    <label>
                        <input type="radio" name="reportType" value="monthly"> Monthly Report
                    </label>
                </div>
                
                <div id="daily-date-container">
                    <label for="report-date">Select Date:</label>
                    <input type="date" id="report-date">
                </div>
                
                <div id="monthly-date-container" style="display: none;">
                    <label for="report-month">Select Month:</label>
                    <input type="month" id="report-month">
                </div>
                
                <button id="generate-report" class="btn-primary">Generate Report</button>
            </div>
            
            <div id="report-results">
                <div class="no-data">Select a date/month and generate report</div>
            </div>
        </section>
        
        <!-- Manage Visitors Section -->
        <section id="manage" class="section">
            <h1>Manage Registered Visitors</h1>
            <div class="search-manage">
                <div class="search-box">
                    <input type="text" id="manage-search" placeholder="Search by name or organization...">
                    <button id="clear-manage-search" class="btn-warning">Clear</button>
                </div>
            </div>
            <div class="table-responsive">
                <table id="manage-visitors-table">
                    <thead>
                        <tr>
                            <th>Name</th>
                            <th>Type</th>
                            <th>Organization / Institution</th>
                            <th>Phone (Adults)</th>
                            <th>Actions</th>
                        </tr>
                    </thead>
                    <tbody id="manage-visitors-body">
                        <tr><td colspan="5" class="no-data">Loading visitors...</td></tr>
                    </tbody>
                </table>
            </div>
        </section>
    </main>
    
    <!-- Edit Visitor Modal -->
    <div id="editModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Edit Visitor Details</h3>
                <span class="close-modal">&times;</span>
            </div>
            <form id="edit-visitor-form">
                <input type="hidden" id="edit-visitor-id">
                <div class="form-group">
                    <label for="edit-name">Full Name</label>
                    <input type="text" id="edit-name" required>
                </div>
                <div class="form-group">
                    <label for="edit-type">Visitor Type</label>
                    <input type="text" id="edit-type" disabled style="background:#e9ecef;">
                </div>
                <div id="edit-adult-fields">
                    <div class="form-group">
                        <label for="edit-organization">Organization/Institution</label>
                        <input type="text" id="edit-organization">
                    </div>
                    <div class="form-group">
                        <label for="edit-phone">Phone Number</label>
                        <input type="tel" id="edit-phone">
                    </div>
                </div>
                <div id="edit-child-fields" style="display:none;">
                    <div class="form-group">
                        <label for="edit-institution">Institution</label>
                        <input type="text" id="edit-institution">
                    </div>
                </div>
                <div class="action-buttons">
                    <button type="submit" class="btn-primary">Update Visitor</button>
                    <button type="button" id="cancel-edit" class="btn-danger">Cancel</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // Data storage using localStorage
        let visitors = JSON.parse(localStorage.getItem('kenyaworksVisitors')) || [];
        let visits = JSON.parse(localStorage.getItem('kenyaworksVisits')) || [];
        
        // ---------- Helper Functions ----------
        function saveData() {
            localStorage.setItem('kenyaworksVisitors', JSON.stringify(visitors));
            localStorage.setItem('kenyaworksVisits', JSON.stringify(visits));
        }
        
        function showAlert(message, type, sectionId = null) {
            const targetSection = sectionId ? document.getElementById(sectionId) : document.querySelector('.section.active');
            if (!targetSection) return;
            const existingAlert = targetSection.querySelector('.alert');
            if (existingAlert) existingAlert.remove();
            const alert = document.createElement('div');
            alert.className = `alert alert-${type}`;
            alert.textContent = message;
            targetSection.insertBefore(alert, targetSection.firstChild);
            setTimeout(() => alert.remove(), 3000);
        }
        
        function getCurrentVisit(visitorId) {
            const today = new Date().toISOString().split('T')[0];
            return visits.find(visit => visit.visitorId === visitorId && visit.date === today && visit.status === 'in');
        }
        
        function updateHomePage() {
            const today = new Date().toISOString().split('T')[0];
            const todayVisits = visits.filter(visit => visit.date === today && visit.status === 'in');
            document.getElementById('total-present').textContent = todayVisits.length;
            const childrenPresent = todayVisits.filter(visit => {
                const visitor = visitors.find(v => v.id === visit.visitorId);
                return visitor && visitor.type === 'child';
            }).length;
            const adultsPresent = todayVisits.filter(visit => {
                const visitor = visitors.find(v => v.id === visit.visitorId);
                return visitor && visitor.type === 'adult';
            }).length;
            document.getElementById('children-present').textContent = childrenPresent;
            document.getElementById('adults-present').textContent = adultsPresent;
            
            const container = document.getElementById('current-visitors');
            if (todayVisits.length === 0) {
                container.innerHTML = '<div class="no-data">No visitors currently in the library</div>';
                return;
            }
            let html = ' <table> <thead><tr><th>Name</th><th>Type</th><th>Organization/Institution</th><th>Time In</th><th>Action</th></tr></thead><tbody>';
            todayVisits.forEach(visit => {
                const visitor = visitors.find(v => v.id === visit.visitorId);
                if (!visitor) return;
                const orgInfo = visitor.type === 'adult' ? visitor.organization : visitor.institution;
                html += `<tr>
                            <td>${escapeHtml(visitor.name)}</td>
                            <td>${visitor.type === 'adult' ? 'Adult' : 'Child'}</td>
                            <td>${escapeHtml(orgInfo || '')}</td>
                            <td>${visit.timeIn}</td>
                            <td><button class="btn btn-danger btn-sm" onclick="toggleCheckInOut('${visitor.id}')">Check Out</button></td>
                         </tr>`;
            });
            html += '</tbody></table>';
            container.innerHTML = html;
        }
        
        function escapeHtml(str) { if(!str) return ''; return str.replace(/[&<>]/g, function(m){if(m==='&') return '&amp;'; if(m==='<') return '&lt;'; if(m==='>') return '&gt;'; return m;}); }
        
        window.toggleCheckInOut = function(visitorId) {
            const currentVisit = getCurrentVisit(visitorId);
            if (currentVisit) {
                currentVisit.timeOut = new Date().toTimeString().split(' ')[0];
                currentVisit.status = 'out';
                showAlert('Checked out successfully!', 'success');
            } else {
                const today = new Date().toISOString().split('T')[0];
                const newVisit = {
                    id: Date.now().toString(),
                    visitorId,
                    date: today,
                    timeIn: new Date().toTimeString().split(' ')[0],
                    timeOut: '',
                    status: 'in'
                };
                visits.push(newVisit);
                showAlert('Checked in successfully!', 'success');
            }
            saveData();
            updateHomePage();
            if (document.getElementById('checkinout').classList.contains('active')) {
                document.getElementById('search-btn').click();
            }
            if (document.getElementById('manage').classList.contains('active')) {
                renderManageVisitors();
            }
        };
        
        // ---------- Manage Visitors ----------
        function renderManageVisitors(filterText = '') {
            const tbody = document.getElementById('manage-visitors-body');
            let filtered = [...visitors];
            if (filterText.trim() !== '') {
                const lowerFilter = filterText.toLowerCase();
                filtered = visitors.filter(v => 
                    v.name.toLowerCase().includes(lowerFilter) || 
                    (v.type === 'adult' && v.organization && v.organization.toLowerCase().includes(lowerFilter)) ||
                    (v.type === 'child' && v.institution && v.institution.toLowerCase().includes(lowerFilter))
                );
            }
            if (filtered.length === 0) {
                tbody.innerHTML = '<tr><td colspan="5" class="no-data">No visitors found</td></tr>';
                return;
            }
            let html = '';
            filtered.forEach(visitor => {
                const orgInfo = visitor.type === 'adult' ? (visitor.organization || '—') : (visitor.institution || '—');
                const phoneInfo = visitor.type === 'adult' ? (visitor.phone || '—') : '—';
                html += `<tr>
                            <td>${escapeHtml(visitor.name)}</td>
                            <td>${visitor.type === 'adult' ? 'Adult' : 'Child'}</td>
                            <td>${escapeHtml(orgInfo)}</td>
                            <td>${escapeHtml(phoneInfo)}</td>
                            <td class="action-buttons">
                                <button class="btn btn-info btn-sm" onclick="openEditModal('${visitor.id}')">Edit</button>
                                <button class="btn btn-danger btn-sm" onclick="deleteVisitor('${visitor.id}')">Delete</button>
                            </td>
                          </tr>`;
            });
            tbody.innerHTML = html;
        }
        
        window.deleteVisitor = function(visitorId) {
            if (confirm('⚠️ Are you sure you want to delete this visitor? All their visit history will also be removed permanently.')) {
                visitors = visitors.filter(v => v.id !== visitorId);
                visits = visits.filter(v => v.visitorId !== visitorId);
                saveData();
                updateHomePage();
                renderManageVisitors(document.getElementById('manage-search')?.value || '');
                showAlert('Visitor deleted successfully!', 'success', 'manage');
                if (document.getElementById('checkinout').classList.contains('active')) {
                    document.getElementById('search-btn').click();
                }
            }
        };
        
        // Modal Logic
        let currentEditId = null;
        const modal = document.getElementById('editModal');
        const closeModalSpan = document.querySelector('.close-modal');
        const cancelEditBtn = document.getElementById('cancel-edit');
        
        window.openEditModal = function(visitorId) {
            const visitor = visitors.find(v => v.id === visitorId);
            if (!visitor) return;
            currentEditId = visitorId;
            document.getElementById('edit-visitor-id').value = visitorId;
            document.getElementById('edit-name').value = visitor.name;
            const typeDisplay = visitor.type === 'adult' ? 'Adult' : 'Child';
            document.getElementById('edit-type').value = typeDisplay;
            
            if (visitor.type === 'adult') {
                document.getElementById('edit-adult-fields').style.display = 'block';
                document.getElementById('edit-child-fields').style.display = 'none';
                document.getElementById('edit-organization').value = visitor.organization || '';
                document.getElementById('edit-phone').value = visitor.phone || '';
            } else {
                document.getElementById('edit-adult-fields').style.display = 'none';
                document.getElementById('edit-child-fields').style.display = 'block';
                document.getElementById('edit-institution').value = visitor.institution || '';
            }
            modal.style.display = 'block';
        };
        
        function closeModal() {
            modal.style.display = 'none';
            currentEditId = null;
        }
        
        function updateVisitorFromModal() {
            const visitorId = document.getElementById('edit-visitor-id').value;
            const visitor = visitors.find(v => v.id === visitorId);
            if (!visitor) return false;
            const newName = document.getElementById('edit-name').value.trim();
            if (!newName) {
                showAlert('Name cannot be empty', 'danger');
                return false;
            }
            visitor.name = newName;
            if (visitor.type === 'adult') {
                visitor.organization = document.getElementById('edit-organization').value.trim();
                visitor.phone = document.getElementById('edit-phone').value.trim();
            } else {
                visitor.institution = document.getElementById('edit-institution').value.trim();
            }
            saveData();
            updateHomePage();
            const currentManageSearch = document.getElementById('manage-search')?.value || '';
            renderManageVisitors(currentManageSearch);
            if (document.getElementById('checkinout').classList.contains('active')) {
                document.getElementById('search-btn').click();
            }
            return true;
        }
        
        if (closeModalSpan) closeModalSpan.onclick = closeModal;
        if (cancelEditBtn) cancelEditBtn.onclick = closeModal;
        window.onclick = function(event) { if (event.target === modal) closeModal(); };
        document.getElementById('edit-visitor-form')?.addEventListener('submit', function(e) {
            e.preventDefault();
            if (updateVisitorFromModal()) {
                closeModal();
                showAlert('Visitor updated successfully!', 'success', 'manage');
            }
        });
        
        // ---------- Report Generation: Daily & Monthly ----------
        function generateReport() {
            const reportType = document.querySelector('input[name="reportType"]:checked').value;
            if (reportType === 'daily') {
                const selectedDate = document.getElementById('report-date').value;
                if (!selectedDate) {
                    showAlert('Please select a date', 'danger', 'report');
                    return;
                }
                const dayVisits = visits.filter(visit => visit.date === selectedDate);
                displayDailyReport(dayVisits, selectedDate);
            } else {
                const selectedMonth = document.getElementById('report-month').value;
                if (!selectedMonth) {
                    showAlert('Please select a month', 'danger', 'report');
                    return;
                }
                const monthVisits = visits.filter(visit => visit.date.startsWith(selectedMonth));
                displayMonthlyReport(monthVisits, selectedMonth);
            }
        }
        
        function displayDailyReport(dayVisits, date) {
            const container = document.getElementById('report-results');
            if (dayVisits.length === 0) {
                container.innerHTML = `<div class="no-data">No visits recorded for ${date}</div>`;
                return;
            }
            const totalVisits = dayVisits.length;
            const childrenVisits = dayVisits.filter(visit => {
                const v = visitors.find(v2 => v2.id === visit.visitorId);
                return v && v.type === 'child';
            }).length;
            const adultVisits = totalVisits - childrenVisits;
            
            let html = `<h2>Daily Report - ${date}</h2>
                        <div class="stats">
                            <div class="stat-card"><div class="stat-number">${totalVisits}</div><div>Total Visits</div></div>
                            <div class="stat-card"><div class="stat-number">${childrenVisits}</div><div>Children Visits</div></div>
                            <div class="stat-card"><div class="stat-number">${adultVisits}</div><div>Adult Visits</div></div>
                        </div>
                        <div class="table-responsive">
                        <table>
                            <thead><tr><th>Name</th><th>Type</th><th>Organization/Institution</th><th>Time In</th><th>Time Out</th><th>Status</th></tr></thead>
                            <tbody>`;
            dayVisits.forEach(visit => {
                const visitor = visitors.find(v => v.id === visit.visitorId);
                if (!visitor) return;
                const orgInfo = visitor.type === 'adult' ? visitor.organization : visitor.institution;
                html += `<tr>
                            <td>${escapeHtml(visitor.name)}</td>
                            <td>${visitor.type === 'adult' ? 'Adult' : 'Child'}</td>
                            <td>${escapeHtml(orgInfo || '')}</td>
                            <td>${visit.timeIn}</td>
                            <td>${visit.timeOut || 'N/A'}</td>
                            <td><span class="status-badge ${visit.status === 'in' ? 'status-in' : 'status-out'}">${visit.status}</span></td>
                         </tr>`;
            });
            html += '</tbody></table></div>';
            container.innerHTML = html;
        }
        
        function displayMonthlyReport(monthVisits, month) {
            const container = document.getElementById('report-results');
            if (monthVisits.length === 0) {
                container.innerHTML = `<div class="no-data">No visits recorded for ${month}</div>`;
                return;
            }
            // Sort by date
            monthVisits.sort((a,b) => a.date.localeCompare(b.date));
            
            const totalVisits = monthVisits.length;
            const childrenVisits = monthVisits.filter(visit => {
                const v = visitors.find(v2 => v2.id === visit.visitorId);
                return v && v.type === 'child';
            }).length;
            const adultVisits = totalVisits - childrenVisits;
            
            // Group by day for a summary or just list all entries? We'll list all entries with date.
            let html = `<h2>Monthly Report - ${month}</h2>
                        <div class="stats">
                            <div class="stat-card"><div class="stat-number">${totalVisits}</div><div>Total Visits</div></div>
                            <div class="stat-card"><div class="stat-number">${childrenVisits}</div><div>Children Visits</div></div>
                            <div class="stat-card"><div class="stat-number">${adultVisits}</div><div>Adult Visits</div></div>
                        </div>
                        <h3>Detailed Visit Log</h3>
                        <div class="table-responsive">
                        <table>
                            <thead><tr><th>Date</th><th>Name</th><th>Type</th><th>Organization/Institution</th><th>Time In</th><th>Time Out</th><th>Status</th></tr></thead>
                            <tbody>`;
            monthVisits.forEach(visit => {
                const visitor = visitors.find(v => v.id === visit.visitorId);
                if (!visitor) return;
                const orgInfo = visitor.type === 'adult' ? visitor.organization : visitor.institution;
                html += `<tr>
                            <td>${visit.date}</td>
                            <td>${escapeHtml(visitor.name)}</td>
                            <td>${visitor.type === 'adult' ? 'Adult' : 'Child'}</td>
                            <td>${escapeHtml(orgInfo || '')}</td>
                            <td>${visit.timeIn}</td>
                            <td>${visit.timeOut || 'N/A'}</td>
                            <td><span class="status-badge ${visit.status === 'in' ? 'status-in' : 'status-out'}">${visit.status}</span></td>
                         </tr>`;
            });
            html += '</tbody></table></div>';
            container.innerHTML = html;
        }
        
        // Toggle between daily and monthly input
        function toggleReportInputs() {
            const reportType = document.querySelector('input[name="reportType"]:checked').value;
            const dailyContainer = document.getElementById('daily-date-container');
            const monthlyContainer = document.getElementById('monthly-date-container');
            if (reportType === 'daily') {
                dailyContainer.style.display = 'flex';
                monthlyContainer.style.display = 'none';
                // set default date if empty
                if (!document.getElementById('report-date').value) {
                    document.getElementById('report-date').value = new Date().toISOString().split('T')[0];
                }
            } else {
                dailyContainer.style.display = 'none';
                monthlyContainer.style.display = 'flex';
                if (!document.getElementById('report-month').value) {
                    const now = new Date();
                    const yearMonth = `${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,'0')}`;
                    document.getElementById('report-month').value = yearMonth;
                }
            }
        }
        
        // ---------- Search in Check In/Out ----------
        document.getElementById('search-btn').addEventListener('click', function() {
            const searchTerm = document.getElementById('search-visitor').value.toLowerCase();
            const results = visitors.filter(visitor => visitor.name.toLowerCase().includes(searchTerm));
            const container = document.getElementById('search-results');
            if (results.length === 0) {
                container.innerHTML = '<div class="no-data">No visitors found</div>';
                return;
            }
            let html = '<table><thead><tr><th>Name</th><th>Type</th><th>Status</th><th>Action</th></tr></thead><tbody>';
            results.forEach(visitor => {
                const currentVisit = getCurrentVisit(visitor.id);
                const status = currentVisit ? 'In' : 'Out';
                const actionText = currentVisit ? 'Check Out' : 'Check In';
                const actionClass = currentVisit ? 'btn-danger' : 'btn-primary';
                html += `<tr>
                            <td>${escapeHtml(visitor.name)}</td>
                            <td>${visitor.type === 'adult' ? 'Adult' : 'Child'}</td>
                            <td><span class="status-badge ${status === 'In' ? 'status-in' : 'status-out'}">${status}</span></td>
                            <td><button class="btn ${actionClass}" onclick="toggleCheckInOut('${visitor.id}')">${actionText}</button></td>
                         </tr>`;
            });
            html += '</tbody></table>';
            container.innerHTML = html;
        });
        
        // ---------- Event Listeners ----------
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                document.querySelectorAll('.nav-link').forEach(item => item.classList.remove('active'));
                this.classList.add('active');
                const sectionId = this.getAttribute('data-section');
                document.querySelectorAll('.section').forEach(section => section.classList.remove('active'));
                document.getElementById(sectionId).classList.add('active');
                if (sectionId === 'manage') renderManageVisitors(document.getElementById('manage-search')?.value || '');
                if (sectionId === 'home') updateHomePage();
                if (sectionId === 'checkinout') document.getElementById('search-btn')?.click();
            });
        });
        
        document.querySelectorAll('input[name="reportType"]').forEach(radio => {
            radio.addEventListener('change', toggleReportInputs);
        });
        
        document.getElementById('generate-report').addEventListener('click', generateReport);
        
        document.getElementById('manage-search')?.addEventListener('input', function(e) {
            renderManageVisitors(e.target.value);
        });
        document.getElementById('clear-manage-search')?.addEventListener('click', function() {
            const searchInput = document.getElementById('manage-search');
            if (searchInput) searchInput.value = '';
            renderManageVisitors('');
        });
        
        // Registration forms
        document.getElementById('adult-registration-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('adult-name').value;
            const organization = document.getElementById('adult-organization').value;
            const phone = document.getElementById('adult-phone').value;
            const newVisitor = { id: Date.now().toString(), name, type: 'adult', organization, phone, registeredAt: new Date().toISOString() };
            visitors.push(newVisitor);
            saveData();
            showAlert('Adult registered successfully!', 'success', 'register');
            this.reset();
            renderManageVisitors(document.getElementById('manage-search')?.value || '');
        });
        
        document.getElementById('child-registration-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('child-name').value;
            const institution = document.getElementById('child-institution').value;
            const newVisitor = { id: Date.now().toString(), name, type: 'child', institution, registeredAt: new Date().toISOString() };
            visitors.push(newVisitor);
            saveData();
            showAlert('Child registered successfully!', 'success', 'register');
            this.reset();
            renderManageVisitors(document.getElementById('manage-search')?.value || '');
        });
        
        document.querySelectorAll('.tab').forEach(tab => {
            tab.addEventListener('click', function() {
                const tabId = this.getAttribute('data-tab');
                document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                this.classList.add('active');
                document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                document.getElementById(`${tabId}-form`).classList.add('active');
            });
        });
        
        // Initialize
        document.addEventListener('DOMContentLoaded', function() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('report-date').value = today;
            const now = new Date();
            const yearMonth = `${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,'0')}`;
            document.getElementById('report-month').value = yearMonth;
            toggleReportInputs();
            updateHomePage();
            renderManageVisitors('');
        });
    </script>
</body>
</html>
