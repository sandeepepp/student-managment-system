<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Student Management (Vanilla JS)</title>
<style>
  body{font-family:system-ui,Segoe UI,Roboto,Arial;margin:24px;background:#f6f8fb;color:#111}
  h1{margin-bottom:6px}
  .app{max-width:900px;margin:0 auto;background:#fff;padding:18px;border-radius:10px;box-shadow:0 6px 20px rgba(12,22,40,0.06)}
  form{display:grid;grid-template-columns:1fr 1fr 120px;gap:8px;margin-bottom:12px}
  input,select{padding:8px;border:1px solid #d6dbe8;border-radius:6px}
  button{padding:9px 12px;border-radius:8px;border:0;background:#2b6cff;color:#fff;cursor:pointer}
  button.danger{background:#e53e3e}
  table{width:100%;border-collapse:collapse;margin-top:8px}
  th,td{padding:8px;border-bottom:1px solid #eef2f7;text-align:left}
  .small{font-size:13px;color:#555}
  .actions button{margin-right:6px;padding:6px 8px;font-size:13px}
  .searchRow{display:flex;gap:8px;align-items:center;margin-bottom:10px}
</style>
</head>
<body>
  <div class="app">
    <h1>Student Management</h1>
    <div class="small">Create, view, update and delete students (data stored in browser memory).</div>

    <div class="searchRow">
      <input id="q" placeholder="Search by name, email or degree..." />
      <button id="clear">Clear</button>
      <div style="margin-left:auto" class="small">Tip: Click a row's Edit to load into form.</div>
    </div>

    <form id="form" onsubmit="return false;">
      <input id="name" placeholder="Full name" required />
      <input id="email" placeholder="Email" required />
      <select id="degree">
        <option value="">Select degree</option>
        <option>BSc</option>
        <option>BCom</option>
        <option>BTech</option>
        <option>MSc</option>
        <option>MTech</option>
      </select>
      <div style="display:flex;gap:8px">
        <button id="save">Add Student</button>
        <button id="reset" type="button" class="danger">Reset</button>
      </div>
    </form>

    <table aria-live="polite">
      <thead><tr><th>#</th><th>Name</th><th>Email</th><th>Degree</th><th>Actions</th></tr></thead>
      <tbody id="tbody"></tbody>
    </table>
  </div>

<script>
(() => {
  const q = (s) => document.querySelector(s);
  const tbody = q('#tbody');
  const inputName = q('#name'), inputEmail = q('#email'), inputDegree = q('#degree');
  const btnSave = q('#save'), btnReset = q('#reset'), inputQ = q('#q'), btnClear = q('#clear');
  let students = []; // in-memory store
  let editId = null;

  function render(list = students) {
    tbody.innerHTML = '';
    if (!list.length) {
      tbody.innerHTML = '<tr><td colspan="5" class="small">No students yet.</td></tr>';
      return;
    }
    list.forEach((s,i) => {
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td>${i+1}</td>
        <td>${escapeHtml(s.name)}</td>
        <td>${escapeHtml(s.email)}</td>
        <td>${escapeHtml(s.degree)}</td>
        <td class="actions">
          <button data-id="${s.id}" class="edit">Edit</button>
          <button data-id="${s.id}" class="delete">Delete</button>
        </td>
      `;
      tbody.appendChild(tr);
    });
  }

  // helpers
  function uid(){ return Date.now().toString(36) + Math.random().toString(36).slice(2,8); }
  function escapeHtml(str){ return String(str).replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;') }
  function resetForm(){
    editId = null;
    inputName.value = '';
    inputEmail.value = '';
    inputDegree.value = '';
    btnSave.textContent = 'Add Student';
  }

  // actions
  btnSave.addEventListener('click', () => {
    const name = inputName.value.trim(), email = inputEmail.value.trim(), degree = inputDegree.value;
    if (!name || !email) return alert('Please fill name and email');
    if (editId) {
      const idx = students.findIndex(s => s.id === editId);
      if (idx >= 0) {
        students[idx].name = name;
        students[idx].email = email;
        students[idx].degree = degree;
      }
    } else {
      students.push({ id: uid(), name, email, degree });
    }
    render();
    resetForm();
  });

  btnReset.addEventListener('click', resetForm);

  tbody.addEventListener('click', (e) => {
    const id = e.target.dataset.id;
    if (!id) return;
    if (e.target.classList.contains('edit')) {
      const s = students.find(x => x.id === id);
      if (!s) return;
      editId = s.id;
      inputName.value = s.name;
      inputEmail.value = s.email;
      inputDegree.value = s.degree;
      btnSave.textContent = 'Save Changes';
      window.scrollTo({top:0,behavior:'smooth'});
    } else if (e.target.classList.contains('delete')) {
      if (!confirm('Delete this student?')) return;
      students = students.filter(x => x.id !== id);
      render();
    }
  });

  inputQ.addEventListener('input', () => {
    const t = inputQ.value.trim().toLowerCase();
    if (!t) return render();
    const filtered = students.filter(s =>
      s.name.toLowerCase().includes(t) ||
      s.email.toLowerCase().includes(t) ||
      (s.degree||'').toLowerCase().includes(t)
    );
    render(filtered);
  });

  btnClear.addEventListener('click', () => { inputQ.value=''; render(); });

  // initial demo data
  students = [
    {id:uid(), name:'Asha Kumari', email:'asha@example.com', degree:'BSc'},
    {id:uid(), name:'Rahul Sharma', email:'rahul@example.com', degree:'BTech'}
  ];
  render();
})();
</script>
</body>
</html>
