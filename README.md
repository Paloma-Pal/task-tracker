<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Task Tracker</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons for clean visuals -->
    <script src="https://unpkg.com/lucide@latest"></script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans min-h-screen pb-12">

    <!-- Header Navigation -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-10">
        <div class="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center gap-2">
                <i data-lucide="check-square" class="text-indigo-600 w-8 h-8"></i>
                <h1 class="text-xl font-bold tracking-tight text-slate-900">TaskFlow</h1>
            </div>
            <button onclick="openModal()" class="flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-lg font-medium transition duration-150">
                <i data-lucide="plus" class="w-5 h-5"></i>
                <span>Add Task</span>
            </button>
        </div>
    </header>

    <main class="max-w-6xl mx-auto px-4 mt-8">
        
        <!-- Dashboard / Statistics Section -->
        <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
            <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
                <div>
                    <p class="text-sm font-medium text-slate-500">Total Tasks</p>
                    <h3 id="stat-total" class="text-3xl font-bold text-slate-900 mt-1">0</h3>
                </div>
                <div class="p-3 bg-indigo-50 text-indigo-600 rounded-lg">
                    <i data-lucide="list" class="w-6 h-6"></i>
                </div>
            </div>
            <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
                <div>
                    <p class="text-sm font-medium text-slate-500">Completed</p>
                    <h3 id="stat-completed" class="text-3xl font-bold text-emerald-600 mt-1">0</h3>
                </div>
                <div class="p-3 bg-emerald-50 text-emerald-600 rounded-lg">
                    <i data-lucide="check-circle-2" class="w-6 h-6"></i>
                </div>
            </div>
            <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
                <div>
                    <p class="text-sm font-medium text-slate-500">Pending</p>
                    <h3 id="stat-pending" class="text-3xl font-bold text-amber-600 mt-1">0</h3>
                </div>
                <div class="p-3 bg-amber-50 text-amber-600 rounded-lg">
                    <i data-lucide="clock" class="w-6 h-6"></i>
                </div>
            </div>
            <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-sm flex flex-col justify-between">
                <div class="flex items-center justify-between w-full mb-2">
                    <p class="text-sm font-medium text-slate-500">Completion Rate</p>
                    <span id="stat-percentage" class="text-sm font-semibold text-indigo-600">0%</span>
                </div>
                <div class="w-full bg-slate-100 rounded-full h-2.5">
                    <div id="stat-progress-bar" class="bg-indigo-600 h-2.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                </div>
            </div>
        </section>

        <!-- Controls Section: Search, Filter, & Sort -->
        <section class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm mb-6 flex flex-col md:flex-row gap-4 items-center justify-between">
            <!-- Search bar -->
            <div class="relative w-full md:w-72">
                <i data-lucide="search" class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 w-5 h-5"></i>
                <input type="text" id="search-input" oninput="handleFilterChange()" placeholder="Search tasks..." class="pl-10 pr-4 py-2 w-full border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500">
            </div>

            <!-- Filters & Sort Actions -->
            <div class="flex flex-wrap gap-3 w-full md:w-auto items-center">
                <!-- Status Filter -->
                <select id="filter-status" onchange="handleFilterChange()" class="border border-slate-200 rounded-lg px-3 py-2 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    <option value="all">All Statuses</option>
                    <option value="pending">Pending</option>
                    <option value="completed">Completed</option>
                </select>

                <!-- Priority Filter -->
                <select id="filter-priority" onchange="handleFilterChange()" class="border border-slate-200 rounded-lg px-3 py-2 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    <option value="all">All Priorities</option>
                    <option value="High">High</option>
                    <option value="Medium">Medium</option>
                    <option value="Low">Low</option>
                </select>

                <!-- Category Filter -->
                <select id="filter-category" onchange="handleFilterChange()" class="border border-slate-200 rounded-lg px-3 py-2 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    <option value="all">All Categories</option>
                    <option value="Work">Work</option>
                    <option value="Personal">Personal</option>
                    <option value="Shopping">Shopping</option>
                    <option value="Others">Others</option>
                </select>

                <!-- Sort Order -->
                <select id="sort-by" onchange="handleFilterChange()" class="border border-slate-200 rounded-lg px-3 py-2 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    <option value="dueDateAsc">Due Date (Soonest)</option>
                    <option value="dueDateDesc">Due Date (Latest)</option>
                    <option value="priorityHigh">Priority (High to Low)</option>
                    <option value="priorityLow">Priority (Low to High)</option>
                </select>
            </div>
        </section>

        <!-- Task Grid/List -->
        <div id="tasks-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- Dynamic Task Cards will render here -->
        </div>

        <!-- Empty State Container -->
        <div id="empty-state" class="hidden flex-col items-center justify-center py-20 bg-white border border-slate-200 rounded-xl">
            <i data-lucide="clipboard-list" class="w-16 h-16 text-slate-300 mb-4"></i>
            <h3 class="text-lg font-semibold text-slate-700">No tasks found</h3>
            <p class="text-slate-500 text-sm mt-1">Try refining your filter or add a new task to get started.</p>
        </div>

    </main>

    <!-- Task Input / Edit Modal -->
    <div id="task-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 flex items-center justify-center hidden">
        <div class="bg-white w-full max-w-lg mx-4 rounded-xl shadow-xl overflow-hidden animate-in fade-in zoom-in duration-200">
            <!-- Modal Header -->
            <div class="px-6 py-4 border-b border-slate-200 flex justify-between items-center">
                <h2 id="modal-title" class="text-lg font-bold text-slate-900">Add New Task</h2>
                <button onclick="closeModal()" class="text-slate-400 hover:text-slate-600 transition">
                    <i data-lucide="x" class="w-6 h-6"></i>
                </button>
            </div>

            <!-- Modal Form -->
            <form id="task-form" onsubmit="handleFormSubmit(event)" class="p-6 space-y-4">
                <input type="hidden" id="task-id">
                
                <!-- Title -->
                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-1" for="task-title">Title *</label>
                    <input type="text" id="task-title" required class="w-full border border-slate-200 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm" placeholder="e.g. Prepare presentation slides">
                </div>

                <!-- Description -->
                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-1" for="task-desc">Description</label>
                    <textarea id="task-desc" rows="3" class="w-full border border-slate-200 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm" placeholder="Add some details about the task..."></textarea>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <!-- Due Date -->
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-1" for="task-due-date">Due Date *</label>
                        <input type="date" id="task-due-date" required class="w-full border border-slate-200 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm">
                    </div>

                    <!-- Category -->
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-1" for="task-category">Category</label>
                        <select id="task-category" class="w-full border border-slate-200 rounded-lg px-3 py-2 bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm">
                            <option value="Work">Work</option>
                            <option value="Personal">Personal</option>
                            <option value="Shopping">Shopping</option>
                            <option value="Others">Others</option>
                        </select>
                    </div>
                </div>

                <!-- Priority -->
                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-1">Priority</label>
                    <div class="grid grid-cols-3 gap-2">
                        <label class="border border-slate-200 rounded-lg p-2.5 flex items-center justify-center gap-2 cursor-pointer hover:bg-slate-50 transition">
                            <input type="radio" name="priority" value="Low" class="text-indigo-600 focus:ring-indigo-500">
                            <span class="text-sm font-medium text-slate-700">Low</span>
                        </label>
                        <label class="border border-slate-200 rounded-lg p-2.5 flex items-center justify-center gap-2 cursor-pointer hover:bg-slate-50 transition">
                            <input type="radio" name="priority" value="Medium" checked class="text-indigo-600 focus:ring-indigo-500">
                            <span class="text-sm font-medium text-slate-700">Medium</span>
                        </label>
                        <label class="border border-slate-200 rounded-lg p-2.5 flex items-center justify-center gap-2 cursor-pointer hover:bg-slate-50 transition">
                            <input type="radio" name="priority" value="High" class="text-indigo-600 focus:ring-indigo-500">
                            <span class="text-sm font-medium text-slate-700">High</span>
                        </label>
                    </div>
                </div>

                <!-- Form Footer Actions -->
                <div class="pt-4 border-t border-slate-100 flex justify-end gap-3">
                    <button type="button" onclick="closeModal()" class="px-4 py-2 border border-slate-200 hover:bg-slate-100 rounded-lg text-slate-700 text-sm font-medium transition">
                        Cancel
                    </button>
                    <button type="submit" class="px-4 py-2 bg-indigo-600 hover:bg-indigo-700 text-white rounded-lg text-sm font-medium transition">
                        Save Task
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Application JavaScript Logic -->
    <script>
        // State variables
        let tasks = [];

        // Priority value map for sorting purposes
        const PRIORITY_MAP = { 'High': 3, 'Medium': 2, 'Low': 1 };

        // Initialize state on DOM load
        document.addEventListener('DOMContentLoaded', () => {
            loadTasks();
            lucide.createIcons();
            setDefaultDate();
        });

        // Initialize default inputs
        function setDefaultDate() {
            const tomorrow = new Date();
            tomorrow.setDate(tomorrow.getDate() + 1);
            document.getElementById('task-due-date').value = tomorrow.toISOString().split('T')[0];
        }

        // Load tasks from LocalStorage
        function loadTasks() {
            const savedTasks = localStorage.getItem('taskFlowTasks');
            if (savedTasks) {
                try {
                    tasks = JSON.parse(savedTasks);
                } catch (e) {
                    tasks = [];
                }
            } else {
                // Pre-populate with default mock data if empty
                tasks = [
                    {
                        id: 'demo-1',
                        title: 'Draft Project Proposal',
                        desc: 'Outline technical requirements, budget structure, and timeline for review.',
                        dueDate: new Date().toISOString().split('T')[0],
                        category: 'Work',
                        priority: 'High',
                        completed: false
                    },
                    {
                        id: 'demo-2',
                        title: 'Grocery shopping',
                        desc: 'Fruits, vegetables, coffee, and milk.',
                        dueDate: new Date().toISOString().split('T')[0],
                        category: 'Shopping',
                        priority: 'Low',
                        completed: true
                    }
                ];
                saveTasks();
            }
            render();
        }

        // Save state changes to LocalStorage
        function saveTasks() {
            localStorage.setItem('taskFlowTasks', JSON.stringify(tasks));
        }

        // Open Modal (Add Mode vs Edit Mode)
        function openModal(taskId = null) {
            const modal = document.getElementById('task-modal');
            const titleInput = document.getElementById('task-title');
            const descInput = document.getElementById('task-desc');
            const dateInput = document.getElementById('task-due-date');
            const categoryInput = document.getElementById('task-category');
            const formIdInput = document.getElementById('task-id');
            const modalTitle = document.getElementById('modal-title');

            modal.classList.remove('hidden');

            if (taskId) {
                // Edit mode
                modalTitle.innerText = "Edit Task";
                const task = tasks.find(t => t.id === taskId);
                if (task) {
                    formIdInput.value = task.id;
                    titleInput.value = task.title;
                    descInput.value = task.desc;
                    dateInput.value = task.dueDate;
                    categoryInput.value = task.category;
                    
                    // Set radio button priority
                    document.querySelector(`input[name="priority"][value="${task.priority}"]`).checked = true;
                }
            } else {
                // Create mode
                modalTitle.innerText = "Add New Task";
                document.getElementById('task-form').reset();
                formIdInput.value = '';
                setDefaultDate();
            }
        }

        // Close Modal
        function closeModal() {
            document.getElementById('task-modal').classList.add('hidden');
        }

        // Handle Add/Edit Form submission
        function handleFormSubmit(event) {
            event.preventDefault();

            const id = document.getElementById('task-id').value;
            const title = document.getElementById('task-title').value.trim();
            const desc = document.getElementById('task-desc').value.trim();
            const dueDate = document.getElementById('task-due-date').value;
            const category = document.getElementById('task-category').value;
            const priority = document.querySelector('input[name="priority"]:checked').value;

            if (id) {
                // Edit existing task
                tasks = tasks.map(t => t.id === id ? { ...t, title, desc, dueDate, category, priority } : t);
            } else {
                // Create new task object
                const newTask = {
                    id: 'task-' + Date.now(),
                    title,
                    desc,
                    dueDate,
                    category,
                    priority,
                    completed: false
                };
                tasks.push(newTask);
            }

            saveTasks();
            closeModal();
            render();
        }

        // Delete a task
        function deleteTask(id) {
            if (confirm("Are you sure you want to delete this task?")) {
                tasks = tasks.filter(t => t.id !== id);
                saveTasks();
                render();
            }
        }

        // Toggle task completion status
        function toggleTaskStatus(id) {
            tasks = tasks.map(t => t.id === id ? { ...t, completed: !t.completed } : t);
            saveTasks();
            render();
        }

        // Trigger render when search filters change
        function handleFilterChange() {
            render();
        }

        // Format dates cleanly
        function formatDate(dateStr) {
            if (!dateStr) return '';
            const options = { month: 'short', day: 'numeric', year: 'numeric' };
            return new Date(dateStr).toLocaleDateString(undefined, options);
        }

        // Return color configurations based on Priority level
        function getPriorityBadgeClass(priority) {
            switch(priority) {
                case 'High':
                    return 'bg-red-50 text-red-700 border border-red-200';
                case 'Medium':
                    return 'bg-amber-50 text-amber-700 border border-amber-200';
                case 'Low':
                default:
                    return 'bg-sky-50 text-sky-700 border border-sky-200';
            }
        }

        // Check if date is overdue (earlier than today, not completed)
        function isOverdue(dueDate, completed) {
            if (completed) return false;
            const today = new Date();
            today.setHours(0,0,0,0);
            const due = new Date(dueDate);
            due.setHours(0,0,0,0);
            return due < today;
        }

        // Update Statistics panel dynamic counters
        function updateStats(filteredTasks = tasks) {
            const total = tasks.length;
            const completed = tasks.filter(t => t.completed).length;
            const pending = total - completed;
            const percent = total > 0 ? Math.round((completed / total) * 100) : 0;

            document.getElementById('stat-total').innerText = total;
            document.getElementById('stat-completed').innerText = completed;
            document.getElementById('stat-pending').innerText = pending;
            document.getElementById('stat-percentage').innerText = `${percent}%`;
            document.getElementById('stat-progress-bar').style.width = `${percent}%`;
        }

        // Filter and sort core logic, then render onto the viewport
        function render() {
            const searchVal = document.getElementById('search-input').value.toLowerCase();
            const statusFilter = document.getElementById('filter-status').value;
            const priorityFilter = document.getElementById('filter-priority').value;
            const categoryFilter = document.getElementById('filter-category').value;
            const sortBy = document.getElementById('sort-by').value;

            // Apply Filters
            let filtered = tasks.filter(task => {
                const matchesSearch = task.title.toLowerCase().includes(searchVal) || 
                                      task.desc.toLowerCase().includes(searchVal);
                
                const matchesStatus = statusFilter === 'all' || 
                                      (statusFilter === 'completed' && task.completed) || 
                                      (statusFilter === 'pending' && !task.completed);

                const matchesPriority = priorityFilter === 'all' || task.priority === priorityFilter;

                const matchesCategory = categoryFilter === 'all' || task.category === categoryFilter;

                return matchesSearch && matchesStatus && matchesPriority && matchesCategory;
            });

            // Apply Sorting
            filtered.sort((a, b) => {
                if (sortBy === 'dueDateAsc') {
                    return new Date(a.dueDate) - new Date(b.dueDate);
                } else if (sortBy === 'dueDateDesc') {
                    return new Date(b.dueDate) - new Date(a.dueDate);
                } else if (sortBy === 'priorityHigh') {
                    return PRIORITY_MAP[b.priority] - PRIORITY_MAP[a.priority];
                } else if (sortBy === 'priorityLow') {
                    return PRIORITY_MAP[a.priority] - PRIORITY_MAP[b.priority];
                }
                return 0;
            });

            // Update Statistics
            updateStats();

            // Dom updates
            const container = document.getElementById('tasks-container');
            const emptyState = document.getElementById('empty-state');
            container.innerHTML = '';

            if (filtered.length === 0) {
                emptyState.classList.remove('hidden');
                emptyState.classList.add('flex');
            } else {
                emptyState.classList.remove('flex');
                emptyState.classList.add('hidden');

                filtered.forEach(task => {
                    const overdue = isOverdue(task.dueDate, task.completed);
                    
                    const taskCard = document.createElement('div');
                    taskCard.className = `bg-white p-5 rounded-xl border transition-all duration-200 ${task.completed ? 'border-slate-100 opacity-75' : 'border-slate-200 hover:shadow-md'}`;
                    
                    taskCard.innerHTML = `
                        <div class="flex flex-col h-full justify-between gap-4">
                            <div>
                                <!-- Top status badge row -->
                                <div class="flex items-center justify-between gap-2 mb-3">
                                    <span class="text-xs font-semibold px-2.5 py-1 rounded-md bg-slate-100 text-slate-600">
                                        ${task.category}
                                    </span>
                                    <span class="text-xs font-semibold px-2.5 py-1 rounded-md ${getPriorityBadgeClass(task.priority)}">
                                        ${task.priority} Priority
                                    </span>
                                </div>

                                <!-- Task content details -->
                                <div class="flex items-start gap-3">
                                    <button onclick="toggleTaskStatus('${task.id}')" class="mt-0.5 rounded-md hover:bg-slate-50 transition p-1 text-slate-400 hover:text-indigo-600">
                                        ${task.completed ? 
                                            `<i data-lucide="check-circle" class="w-5 h-5 text-emerald-500 fill-emerald-50"></i>` : 
                                            `<i data-lucide="circle" class="w-5 h-5 text-slate-300"></i>`
                                        }
                                    </button>
                                    <div class="flex-1 min-w-0">
                                        <h4 class="text-base font-bold text-slate-900 leading-snug break-words ${task.completed ? 'line-through text-slate-400 font-medium' : ''}">
                                            ${task.title}
                                        </h4>
                                        <p class="text-sm text-slate-500 mt-1 line-clamp-3 break-words ${task.completed ? 'line-through text-slate-300' : ''}">
                                            ${task.desc || 'No description provided.'}
                                        </p>
                                    </div>
                                </div>
                            </div>

                            <!-- Bottom timeline and actions row -->
                            <div class="flex items-center justify-between border-t border-slate-100 pt-3.5 mt-2">
                                <div class="flex items-center gap-1.5 text-xs font-medium ${overdue ? 'text-red-500' : 'text-slate-400'}">
                                    <i data-lucide="calendar" class="w-4 h-4"></i>
                                    <span>${formatDate(task.dueDate)}</span>
                                    ${overdue ? '<span class="bg-red-50 text-red-500 px-1 rounded font-semibold text-[10px]">OVERDUE</span>' : ''}
                                </div>

                                <div class="flex items-center gap-1">
                                    <button onclick="openModal('${task.id}')" class="p-1.5 hover:bg-slate-100 text-slate-500 hover:text-indigo-600 rounded-lg transition" title="Edit Task">
                                        <i data-lucide="edit-2" class="w-4 h-4"></i>
                                    </button>
                                    <button onclick="deleteTask('${task.id}')" class="p-1.5 hover:bg-slate-100 text-slate-500 hover:text-red-600 rounded-lg transition" title="Delete Task">
                                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                                    </button>
                                </div>
                            </div>
                        </div>
                    `;
                    container.appendChild(taskCard);
                });
            }
            
            // Re-render the icons on newly appended nodes
            lucide.createIcons();
        }
    </script>
</body>
</html>
