# project
student information
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Information System</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        /* Main Container */
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        /* Header with School Name */
        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
            border-bottom: 5px solid #ffd700;
        }

        .header h1 {
            font-size: 2.5em;
            font-weight: 700;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
        }

        /* Main Content */
        .content {
            padding: 30px;
            background: #f8f9fa;
        }

        /* Search Bar Section */
        .search-section {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            margin-bottom: 30px;
        }

        .search-title {
            font-size: 1.3em;
            color: #333;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .search-title i {
            color: #667eea;
        }

        .search-box {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .search-input-wrapper {
            flex: 1;
            position: relative;
        }

        .search-input-wrapper i {
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            color: #999;
        }

        #searchInput {
            width: 100%;
            padding: 15px 15px 15px 45px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1em;
            transition: all 0.3s ease;
        }

        #searchInput:focus {
            border-color: #667eea;
            outline: none;
            box-shadow: 0 0 0 3px rgba(102,126,234,0.1);
        }

        .search-stats {
            color: #666;
            font-size: 0.9em;
        }

        /* Add Student Button */
        .add-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 10px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            transition: all 0.3s ease;
            border: none;
        }

        .add-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(102,126,234,0.4);
        }

        /* Student Form Modal */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }

        .modal {
            background: white;
            border-radius: 20px;
            width: 90%;
            max-width: 600px;
            max-height: 90vh;
            overflow-y: auto;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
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
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .modal-header h2 {
            font-size: 1.5em;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .close-btn {
            background: none;
            border: none;
            color: white;
            font-size: 1.5em;
            cursor: pointer;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background 0.3s ease;
        }

        .close-btn:hover {
            background: rgba(255,255,255,0.2);
        }

        .modal-body {
            padding: 30px;
        }

        /* Form Styles */
        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
            font-size: 0.95em;
        }

        .form-group label i {
            color: #667eea;
            margin-right: 8px;
            width: 20px;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 1em;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            border-color: #667eea;
            outline: none;
            box-shadow: 0 0 0 3px rgba(102,126,234,0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 80px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .form-actions {
            display: flex;
            gap: 15px;
            margin-top: 30px;
        }

        .submit-btn {
            flex: 1;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            transition: all 0.3s ease;
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(102,126,234,0.4);
        }

        .cancel-btn {
            flex: 1;
            background: #f8f9fa;
            color: #666;
            border: 2px solid #e0e0e0;
            padding: 15px;
            border-radius: 8px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            transition: all 0.3s ease;
        }

        .cancel-btn:hover {
            background: #e0e0e0;
        }

        /* Students Table */
        .table-container {
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            overflow: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        thead {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        th {
            padding: 15px;
            text-align: left;
            font-weight: 600;
            font-size: 0.95em;
            white-space: nowrap;
        }

        th i {
            margin-right: 8px;
        }

        td {
            padding: 15px;
            border-bottom: 1px solid #e0e0e0;
            color: #333;
        }

        tr:hover {
            background: #f8f9fa;
        }

        .action-btns {
            display: flex;
            gap: 10px;
        }

        .edit-btn, .delete-btn {
            padding: 8px 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 0.9em;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: all 0.3s ease;
        }

        .edit-btn {
            background: #ffd93e;
            color: #333;
        }

        .edit-btn:hover {
            background: #ffc107;
            transform: translateY(-2px);
        }

        .delete-btn {
            background: #ff6b6b;
            color: white;
        }

        .delete-btn:hover {
            background: #ff5252;
            transform: translateY(-2px);
        }

        /* Empty State */
        .empty-state {
            text-align: center;
            padding: 50px;
            color: #999;
        }

        .empty-state i {
            font-size: 5em;
            margin-bottom: 20px;
            color: #e0e0e0;
        }

        .empty-state p {
            font-size: 1.2em;
        }

        /* Stats Bar */
        .stats-bar {
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .stat-card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            flex: 1;
            min-width: 150px;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .stat-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5em;
        }

        .stat-info h3 {
            font-size: 1.5em;
            color: #333;
            margin-bottom: 5px;
        }

        .stat-info p {
            color: #666;
            font-size: 0.9em;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .content {
                padding: 15px;
            }

            .header h1 {
                font-size: 1.8em;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .search-box {
                flex-direction: column;
            }

            .add-btn {
                width: 100%;
                justify-content: center;
            }

            th, td {
                padding: 10px;
                font-size: 0.9em;
            }

            .action-btns {
                flex-direction: column;
            }
        }
    </style>
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <div class="container">
        <!-- Header with School Name -->
        <div class="header">
            <h1><i class="fas fa-school"></i> YAHYA CADET SCHOOL</h1>
            <p><i class="fas fa-user-graduate"></i> Student Information Management System</p>
        </div>

        <!-- Main Content -->
        <div class="content">
            <!-- Stats Bar -->
            <div class="stats-bar">
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <div class="stat-info">
                        <h3 id="totalStudents">0</h3>
                        <p>Total Students</p>
                    </div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-male"></i>
                    </div>
                    <div class="stat-info">
                        <h3 id="totalMales">0</h3>
                        <p>Boys</p>
                    </div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-female"></i>
                    </div>
                    <div class="stat-info">
                        <h3 id="totalFemales">0</h3>
                        <p>Girls</p>
                    </div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-search"></i>
                    </div>
                    <div class="stat-info">
                        <h3 id="searchCount">0</h3>
                        <p>Showing</p>
                    </div>
                </div>
            </div>

            <!-- Search Section -->
            <div class="search-section">
                <div class="search-title">
                    <i class="fas fa-search"></i>
                    <span>Search Students</span>
                </div>
                <div class="search-box">
                    <div class="search-input-wrapper">
                        <i class="fas fa-search"></i>
                        <input type="text" id="searchInput" placeholder="Search by name or roll number...">
                    </div>
                    <button class="add-btn" onclick="openAddModal()">
                        <i class="fas fa-plus-circle"></i>
                        Add New Student
                    </button>
                </div>
                <div class="search-stats" id="searchStats">
                    Showing all students
                </div>
            </div>

            <!-- Students Table -->
            <div class="table-container">
                <table id="studentTable">
                    <thead>
                        <tr>
                            <th><i class="fas fa-user"></i> Name</th>
                            <th><i class="fas fa-hashtag"></i> Roll No</th>
                            <th><i class="fas fa-user-tie"></i> Father Name</th>
                            <th><i class="fas fa-id-card"></i> Father ID</th>
                            <th><i class="fas fa-phone"></i> Phone</th>
                            <th><i class="fas fa-map-marker-alt"></i> Address</th>
                            <th><i class="fas fa-cog"></i> Actions</th>
                        </tr>
                    </thead>
                    <tbody id="studentTableBody">
                        <!-- Data will be inserted here -->
                    </tbody>
                </table>
                <div id="emptyState" class="empty-state" style="display: none;">
                    <i class="fas fa-user-slash"></i>
                    <p>No students found</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Add/Edit Student Modal -->
    <div class="modal-overlay" id="studentModal">
        <div class="modal">
            <div class="modal-header">
                <h2><i class="fas fa-user-plus" id="modalIcon"></i> <span id="modalTitle">Add New Student</span></h2>
                <button class="close-btn" onclick="closeModal()"><i class="fas fa-times"></i></button>
            </div>
            <div class="modal-body">
                <form id="studentForm" onsubmit="saveStudent(event)">
                    <input type="hidden" id="studentId">
                    
                    <div class="form-group">
                        <label><i class="fas fa-user"></i> Student Full Name *</label>
                        <input type="text" id="studentName" required placeholder="Enter student name">
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label><i class="fas fa-hashtag"></i> Roll Number *</label>
                            <input type="text" id="rollNumber" required placeholder="Enter roll number">
                        </div>
                        <div class="form-group">
                            <label><i class="fas fa-venus-mars"></i> Gender</label>
                            <select id="gender" style="width: 100%; padding: 12px 15px; border: 2px solid #e0e0e0; border-radius: 8px;">
                                <option value="Male">Male</option>
                                <option value="Female">Female</option>
                                <option value="Other">Other</option>
                            </select>
                        </div>
                    </div>

                    <div class="form-group">
                        <label><i class="fas fa-user-tie"></i> Father's Full Name *</label>
                        <input type="text" id="fatherName" required placeholder="Enter father name">
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label><i class="fas fa-id-card"></i> Father ID Card Number *</label>
                            <input type="text" id="fatherId" required placeholder="XXXXX-XXXXXXX-X">
                        </div>
                        <div class="form-group">
                            <label><i class="fas fa-phone"></i> Phone Number *</label>
                            <input type="tel" id="phone" required placeholder="03XX-XXXXXXX">
                        </div>
                    </div>

                    <div class="form-group">
                        <label><i class="fas fa-map-marker-alt"></i> Complete Address *</label>
                        <textarea id="address" required placeholder="Enter complete address"></textarea>
                    </div>

                    <div class="form-actions">
                        <button type="submit" class="submit-btn">
                            <i class="fas fa-save"></i> Save Student
                        </button>
                        <button type="button" class="cancel-btn" onclick="closeModal()">
                            <i class="fas fa-times"></i> Cancel
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <script>
        // Student Data Array
        let students = [];
        let editingId = null;

        // Load data from localStorage
        function loadStudents() {
            const saved = localStorage.getItem('students');
            if (saved) {
                students = JSON.parse(saved);
            } else {
                // Sample data
                students = [
                    {
                        id: 1,
                        name: 'Ali Raza',
                        rollNo: '101',
                        gender: 'Male',
                        fatherName: 'Muhammad Raza',
                        fatherId: '42101-1234567-1',
                        phone: '0300-1234567',
                        address: 'House #123, Block A, Gulshan-e-Iqbal, Karachi'
                    },
                    {
                        id: 2,
                        name: 'Sana Khan',
                        rollNo: '102',
                        gender: 'Female',
                        fatherName: 'Khan Muhammad',
                        fatherId: '42101-7654321-2',
                        phone: '0301-9876543',
                        address: 'Flat #45, Paradise Heights, Lahore'
                    }
                ];
            }
            renderTable();
            updateStats();
        }

        // Save to localStorage
        function saveToLocalStorage() {
            localStorage.setItem('students', JSON.stringify(students));
            updateStats();
        }

        // Render table
        function renderTable(filteredStudents = null) {
            const tbody = document.getElementById('studentTableBody');
            const emptyState = document.getElementById('emptyState');
            const table = document.getElementById('studentTable');
            
            const dataToShow = filteredStudents || students;
            
            if (dataToShow.length === 0) {
                table.style.display = 'none';
                emptyState.style.display = 'block';
            } else {
                table.style.display = 'table';
                emptyState.style.display = 'none';
                
                tbody.innerHTML = dataToShow.map(student => `
                    <tr>
                        <td><i class="fas fa-user" style="color: #667eea; margin-right: 8px;"></i>${student.name}</td>
                        <td><span style="background: #667eea; color: white; padding: 3px 10px; border-radius: 20px;">${student.rollNo}</span></td>
                        <td>${student.fatherName}</td>
                        <td>${student.fatherId}</td>
                        <td><i class="fas fa-phone" style="color: #28a745; margin-right: 8px;"></i>${student.phone}</td>
                        <td><i class="fas fa-map-marker-alt" style="color: #dc3545; margin-right: 8px;"></i>${student.address}</td>
                        <td>
                            <div class="action-btns">
                                <button class="edit-btn" onclick="editStudent(${student.id})">
                                    <i class="fas fa-edit"></i> Edit
                                </button>
                                <button class="delete-btn" onclick="deleteStudent(${student.id})">
                                    <i class="fas fa-trash"></i> Delete
                                </button>
                            </div>
                        </td>
                    </tr>
                `).join('');
            }
            
            updateSearchStats(dataToShow.length);
        }

        // Update statistics
        function updateStats() {
            document.getElementById('totalStudents').textContent = students.length;
            
            const males = students.filter(s => s.gender === 'Male').length;
            const females = students.filter(s => s.gender === 'Female').length;
            
            document.getElementById('totalMales').textContent = males;
            document.getElementById('totalFemales').textContent = females;
        }

        // Update search stats
        function updateSearchStats(count) {
            document.getElementById('searchCount').textContent = count;
            document.getElementById('searchStats').textContent = 
                count === students.length ? 
                `Showing all ${count} students` : 
                `Showing ${count} of ${students.length} students`;
        }

        // Search functionality
        document.getElementById('searchInput').addEventListener('input', function(e) {
            const searchTerm = e.target.value.toLowerCase();
            
            if (searchTerm === '') {
                renderTable();
                return;
            }
            
            const filtered = students.filter(student => 
                student.name.toLowerCase().includes(searchTerm) ||
                student.rollNo.toLowerCase().includes(searchTerm) ||
                student.fatherName.toLowerCase().includes(searchTerm)
            );
            
            renderTable(filtered);
        });

        // Modal functions
        function openAddModal() {
            editingId = null;
            document.getElementById('modalTitle').textContent = 'Add New Student';
            document.getElementById('modalIcon').className = 'fas fa-user-plus';
            document.getElementById('studentForm').reset();
            document.getElementById('studentId').value = '';
            document.getElementById('studentModal').style.display = 'flex';
        }

        function closeModal() {
            document.getElementById('studentModal').style.display = 'none';
        }

        // Edit student
        function editStudent(id) {
            const student = students.find(s => s.id === id);
            if (!student) return;
            
            editingId = id;
            document.getElementById('modalTitle').textContent = 'Edit Student';
            document.getElementById('modalIcon').className = 'fas fa-user-edit';
            document.getElementById('studentId').value = student.id;
            document.getElementById('studentName').value = student.name;
            document.getElementById('rollNumber').value = student.rollNo;
            document.getElementById('gender').value = student.gender || 'Male';
            document.getElementById('fatherName').value = student.fatherName;
            document.getElementById('fatherId').value = student.fatherId;
            document.getElementById('phone').value = student.phone;
            document.getElementById('address').value = student.address;
            
            document.getElementById('studentModal').style.display = 'flex';
        }

        // Save student (Add or Update)
        function saveStudent(event) {
            event.preventDefault();
            
            const studentData = {
                id: editingId || Date.now(),
                name: document.getElementById('studentName').value,
                rollNo: document.getElementById('rollNumber').value,
                gender: document.getElementById('gender').value,
                fatherName: document.getElementById('fatherName').value,
                fatherId: document.getElementById('fatherId').value,
                phone: document.getElementById('phone').value,
                address: document.getElementById('address').value
            };
            
            if (editingId) {
                // Update existing student
                const index = students.findIndex(s => s.id === editingId);
                if (index !== -1) {
                    students[index] = studentData;
                }
            } else {
                // Add new student
                students.push(studentData);
            }
            
            saveToLocalStorage();
            renderTable();
            closeModal();
        }

        // Delete student
        function deleteStudent(id) {
            if (confirm('Are you sure you want to delete this student?')) {
                students = students.filter(s => s.id !== id);
                saveToLocalStorage();
                renderTable();
            }
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('studentModal');
            if (event.target === modal) {
                closeModal();
            }
        };

        // Initialize
        loadStudents();
    </script>
</body>
</html>
