<!DOCTYPE html>
<html lang="es">
<head>
    <title>Solicitud de Retiro de los estudiantes por situaciones fortuitas o de fuerza mayor</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="icon" type="image/png" href="../images/icons/favicon.ico"/>
    <link rel="stylesheet" type="text/css" href="../vendor/bootstrap/css/bootstrap.min.css">
    <link rel="stylesheet" type="text/css" href="../fonts/font-awesome-4.7.0/css/font-awesome.min.css">
    <link rel="stylesheet" type="text/css" href="../vendor/animate/animate.css">
    <link rel="stylesheet" type="text/css" href="../vendor/css-hamburgers/hamburgers.min.css">
    <link rel="stylesheet" type="text/css" href="../vendor/select2/select2.min.css">
    <link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/1.13.6/css/jquery.dataTables.min.css">
    <link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/1.13.6/css/dataTables.bootstrap4.min.css">
    <link rel="stylesheet" type="text/css" href="../css/util.css">
    <link rel="stylesheet" type="text/css" href="../css/main.css">
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-light bg-light shadow-sm">
        <div class="container">
            <a class="navbar-brand" href="dashboard.php">Instituto</a>
            <div class="ms-auto d-flex align-items-center">
                <span class="me-3">Usuario: <strong id="user-email"></strong></span>
                <button id="logout" class="btn btn-outline-danger btn-sm">Cerrar sesión</button>
            </div>
        </div>
    </nav>
    <main class="container py-5">
        <div class="d-flex align-items-center mb-4">
            <h1 class="me-3">Solicitud de Retiro de los estudiantes por situaciones fortuitas o de fuerza mayor</h1>
            <span class="badge bg-primary">Alumno</span>
        </div>
        <form id="retiro-form" class="row g-3">
            <div class="col-md-4">
                <label class="form-label">Periodo académico</label>
                <select id="periodo" class="form-select" required>
                    <option value="">Selecciona…</option>
                    <option>2025-1</option>
                    <option>2025-2</option>
                </select>
            </div>
            <div class="col-md-4">
                <label class="form-label">Carrera</label>
                <select id="carrera" class="form-select" required>
                    <option value="">Selecciona…</option>
                    <option>Ingeniería de Sistemas</option>
                    <option>Matemáticas</option>
                </select>
            </div>
            <div class="col-md-4">
                <label class="form-label">Asignatura</label>
                <select id="asignatura" class="form-select" required>
                    <option value="">Selecciona…</option>
                </select>
            </div>
            <div class="col-12">
                <div id="info-asignatura" class="card d-none">
                    <div class="card-body">
                        <div class="row g-3">
                            <div class="col-md-2"><div class="fw-bold">Vigente</div><div id="vigente"></div></div>
                            <div class="col-md-2"><div class="fw-bold">Inscrito</div><div id="inscrito"></div></div>
                            <div class="col-md-3"><div class="fw-bold">Calificaciones</div><div id="calificaciones"></div></div>
                            <div class="col-md-3"><div class="fw-bold">Asistencias</div><div id="asistencias"></div></div>
                            <div class="col-md-2"><div class="fw-bold">Estado</div><div id="estado"></div></div>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-12">
                <button class="btn btn-success">Crear solicitud</button>
            </div>
        </form>

        <hr class="my-5"/>

        <div class="d-flex align-items-center mb-3">
            <h2 class="me-3">Histórico de solicitudes</h2>
            <span class="badge bg-secondary">Alumno</span>
        </div>
        <div class="table-responsive shadow-sm">
            <table class="table table-striped table-hover mb-0" id="tabla-historico">
                <thead class="table-light">
                    <tr>
                        <th>#</th>
                        <th>Periodo</th>
                        <th>Carrera</th>
                        <th>Asignatura</th>
                        <th>Estado</th>
                        <th>Fecha</th>
                        <th>Acciones</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </div>
        <div class="modal fade" id="detalleAlumnoModal" tabindex="-1" aria-hidden="true">
            <div class="modal-dialog modal-lg">
                <div class="modal-content">
                    <div class="modal-header">
                        <h5 class="modal-title">Detalle de solicitud</h5>
                        <button type="button" class="close" data-dismiss="modal" aria-label="Cerrar"><span aria-hidden="true">&times;</span></button>
                    </div>
                    <div class="modal-body">
                        <div class="row g-3">
                            <div class="col-md-6"><div class="fw-bold">Periodo</div><div id="al-det-periodo"></div></div>
                            <div class="col-md-6"><div class="fw-bold">Fecha</div><div id="al-det-fecha"></div></div>
                            <div class="col-md-6"><div class="fw-bold">Carrera</div><div id="al-det-carrera"></div></div>
                            <div class="col-md-6"><div class="fw-bold">Asignatura</div><div id="al-det-asignatura"></div></div>
                        </div>
                        <hr/>
                        <div class="row g-3">
                            <div class="col-md-2"><div class="fw-bold">Vigente</div><div id="al-det-vigente"></div></div>
                            <div class="col-md-2"><div class="fw-bold">Inscrito</div><div id="al-det-inscrito"></div></div>
                            <div class="col-md-3"><div class="fw-bold">Calificaciones</div><div id="al-det-calificaciones"></div></div>
                            <div class="col-md-3"><div class="fw-bold">Asistencias</div><div id="al-det-asistencias"></div></div>
                            <div class="col-md-2"><div class="fw-bold">Curso</div><div id="al-det-estadoCurso"></div></div>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-dismiss="modal">Cerrar</button>
                    </div>
                </div>
            </div>
        </div>
    </main>
    <script src="../vendor/jquery/jquery-3.2.1.min.js"></script>
    <script src="../vendor/bootstrap/js/popper.js"></script>
    <script src="../vendor/bootstrap/js/bootstrap.min.js"></script>
    <script src="https://cdn.datatables.net/1.13.6/js/jquery.dataTables.min.js"></script>
    <script src="https://cdn.datatables.net/1.13.6/js/dataTables.bootstrap4.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    <script src="https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js"></script>
    <script src="../js/main.js"></script>
    <script>
    (function(){
        var data = {
            "Ingeniería de Sistemas": [
                { nombre: "Programación I", vigente: true, inscrito: true, calificaciones: [80, 75, 90], asistencias: 92, estado: "Aprobado" },
                { nombre: "Bases de Datos", vigente: true, inscrito: true, calificaciones: [65, 70, 68], asistencias: 85, estado: "Reprobado" }
            ],
            "Matemáticas": [
                { nombre: "Álgebra I", vigente: true, inscrito: true, calificaciones: [70, 72, 68], asistencias: 88, estado: "Aprobado" },
                { nombre: "Cálculo II", vigente: false, inscrito: false, calificaciones: [], asistencias: 0, estado: "No cursada" }
            ]
        };

        function fillAsignaturas(){
            var carrera = document.getElementById('carrera').value;
            var sel = document.getElementById('asignatura');
            sel.innerHTML = '<option value="">Selecciona…</option>';
            if(!carrera || !data[carrera]) return;
            data[carrera].forEach(function(a){
                var opt = document.createElement('option');
                opt.value = a.nombre;
                opt.textContent = a.nombre;
                sel.appendChild(opt);
            });
        }

        function showInfo(){
            var carrera = document.getElementById('carrera').value;
            var nombre = document.getElementById('asignatura').value;
            var info = document.getElementById('info-asignatura');
            if(!carrera || !nombre){ info.classList.add('d-none'); return; }
            var asign = (data[carrera]||[]).find(function(x){ return x.nombre===nombre; });
            if(!asign){ info.classList.add('d-none'); return; }
            document.getElementById('vigente').textContent = asign.vigente ? 'Sí' : 'No';
            document.getElementById('inscrito').textContent = asign.inscrito ? 'Sí' : 'No';
            document.getElementById('calificaciones').textContent = asign.calificaciones.length ? (asign.calificaciones.join(', ') + ' (promedio ' + Math.round(asign.calificaciones.reduce(function(a,b){return a+b;},0)/asign.calificaciones.length) + ')') : 'Sin registros';
            document.getElementById('asistencias').textContent = asign.asistencias + '%';
            document.getElementById('estado').textContent = asign.estado;
            info.classList.remove('d-none');
        }

        function getAuth(){
            try{ var raw = localStorage.getItem('auth'); return raw? JSON.parse(raw): null; }catch(e){ return null; }
        }

        function getHistorico(){
            try{ var raw = localStorage.getItem('solicitudes'); var arr = raw? JSON.parse(raw): []; return arr.filter(function(x){ var a=getAuth(); return a && x.email===a.email; }); }catch(e){ return []; }
        }

        function setHistorico(list){
            try{
                var all = []; var raw = localStorage.getItem('solicitudes'); if(raw) all = JSON.parse(raw);
                var auth = getAuth();
                var others = all.filter(function(x){ return !auth || x.email!==auth.email; });
                localStorage.setItem('solicitudes', JSON.stringify(others.concat(list)));
            }catch(e){}
        }

        var dtHist = null;
        function initDataTable(){
            if(!dtHist){
                dtHist = $('#tabla-historico').DataTable({
                    language: { url: 'https://cdn.datatables.net/plug-ins/1.13.6/i18n/es-ES.json' },
                    order: [[0,'asc']]
                });
            }
        }
        function renderHistorico(){
            initDataTable();
            var list = getHistorico();
            dtHist.clear();
            list.forEach(function(item, idx){
                var acciones = '<div class="btn-group btn-group-sm" role="group">'+
                    '<button class="btn btn-info" data-det="'+item.id+'">Detalles</button>'+
                    '<button class="btn btn-secondary" data-pdf="'+item.id+'">PDF</button>'+
                '</div>';
                var estadoHtml = '<span class="badge '+(item.estado==='Aprobada'?'bg-success':(item.estado==='Negada'?'bg-danger':'bg-warning text-dark'))+'">'+item.estado+'</span>';
                dtHist.row.add([ (idx+1), item.periodo, item.carrera, item.asignatura, estadoHtml, item.fecha, acciones ]);
            });
            dtHist.draw();
        }
        $('#tabla-historico').on('click','button[data-det]', function(){
            var id=this.getAttribute('data-det');
            var list = getHistorico();
            var item = list.find(function(x){ return x.id===id; });
            if(!item) return;
            document.getElementById('al-det-periodo').textContent = item.periodo;
            document.getElementById('al-det-fecha').textContent = item.fecha;
            document.getElementById('al-det-carrera').textContent = item.carrera;
            document.getElementById('al-det-asignatura').textContent = item.asignatura;
            var det = item.detalle || null;
            if(!det){
                var info = ((data[item.carrera]||[]).find(function(a){ return a.nombre===item.asignatura; })) || null;
                det = info ? { vigente: info.vigente, inscrito: info.inscrito, calificaciones: info.calificaciones, asistencias: info.asistencias, estadoCurso: info.estado } : null;
            }
            document.getElementById('al-det-vigente').textContent = det && det.vigente ? 'Sí':'No';
            document.getElementById('al-det-inscrito').textContent = det && det.inscrito ? 'Sí':'No';
            document.getElementById('al-det-calificaciones').textContent = det && det.calificaciones && det.calificaciones.length ? (det.calificaciones.join(', ') + ' (promedio ' + Math.round(det.calificaciones.reduce(function(a,b){return a+b;},0)/det.calificaciones.length) + ')') : 'Sin registros';
            document.getElementById('al-det-asistencias').textContent = det && det.asistencias!=null ? det.asistencias+'%' : '-';
            document.getElementById('al-det-estadoCurso').textContent = det && det.estadoCurso ? det.estadoCurso : '-';
            $('#detalleAlumnoModal').modal('show');
        });
        $('#tabla-historico').on('click','button[data-pdf]', function(){
            var id=this.getAttribute('data-pdf');
            var list = getHistorico();
            var item = list.find(function(x){ return x.id===id; });
            if(!item) return;
            var auth = getAuth();
            var det = item.detalle || null;
            if(!det){
                var info = ((data[item.carrera]||[]).find(function(a){ return a.nombre===item.asignatura; })) || null;
                det = info ? { vigente: info.vigente, inscrito: info.inscrito, calificaciones: info.calificaciones, asistencias: info.asistencias, estadoCurso: info.estado } : null;
            }
            var avg = det && det.calificaciones && det.calificaciones.length ? Math.round(det.calificaciones.reduce(function(a,b){return a+b;},0)/det.calificaciones.length) : null;
            var doc = new window.jspdf.jsPDF();
            doc.setFontSize(18);
            doc.text('Solicitud de Retiro Voluntario', 20, 20);
            doc.setFontSize(12);
            var y=35;
            doc.text('Alumno: '+(auth? auth.email: ''), 20, y); y+=8;
            doc.text('Periodo: '+item.periodo, 20, y); y+=8;
            doc.text('Fecha: '+item.fecha, 20, y); y+=8;
            doc.text('Carrera: '+item.carrera, 20, y); y+=8;
            doc.text('Asignatura: '+item.asignatura, 20, y); y+=12;
            doc.text('Detalle de la asignatura:', 20, y); y+=8;
            doc.text('Vigente: '+(det && det.vigente? 'Sí':'No'), 28, y); y+=8;
            doc.text('Inscrito: '+(det && det.inscrito? 'Sí':'No'), 28, y); y+=8;
            doc.text('Calificaciones: '+(det && det.calificaciones && det.calificaciones.length? det.calificaciones.join(', '): 'Sin registros'), 28, y); y+=8;
            doc.text('Promedio: '+(avg!=null? String(avg): '-'), 28, y); y+=8;
            doc.text('Asistencias: '+(det && det.asistencias!=null? String(det.asistencias)+'%':'-'), 28, y); y+=8;
            doc.text('Estado del curso: '+(det && det.estadoCurso? det.estadoCurso:'-'), 28, y); y+=12;
            doc.text('Estado de la solicitud: '+item.estado, 20, y);
            doc.save('solicitud-'+item.id+'.pdf');
        });

        function seedDemo(){
            var auth = getAuth(); if(!auth) return;
            var current = getHistorico(); if(current && current.length) return;
            var t=Date.now();
            var base = [
                { id: 'seed-'+t+'-1', email: auth.email, periodo: '2025-1', carrera: 'Ingeniería de Sistemas', asignatura: 'Programación I', estado: 'Aprobada', fecha: '2025-12-01' },
                { id: 'seed-'+t+'-2', email: auth.email, periodo: '2025-2', carrera: 'Matemáticas', asignatura: 'Álgebra I', estado: 'Pendiente', fecha: '2025-12-08' },
                { id: 'seed-'+t+'-3', email: auth.email, periodo: '2025-1', carrera: 'Ingeniería de Sistemas', asignatura: 'Bases de Datos', estado: 'Negada', fecha: '2025-11-28' }
            ];
            base = base.map(function(it){
                var info = ((data[it.carrera]||[]).find(function(a){ return a.nombre===it.asignatura; })) || null;
                if(info){ it.detalle = { vigente: info.vigente, inscrito: info.inscrito, calificaciones: info.calificaciones, asistencias: info.asistencias, estadoCurso: info.estado }; }
                return it;
            });
            setHistorico(base);
        }

        document.getElementById('carrera').addEventListener('change', function(){ fillAsignaturas(); showInfo(); });
        document.getElementById('asignatura').addEventListener('change', showInfo);

        document.getElementById('retiro-form').addEventListener('submit', function(e){
            e.preventDefault();
            var periodo = document.getElementById('periodo').value;
            var carrera = document.getElementById('carrera').value;
            var asignatura = document.getElementById('asignatura').value;
            if(!periodo || !carrera || !asignatura){
                if(window.Swal){ Swal.fire({icon:'warning',title:'Campos faltantes',text:'Completa todos los campos'}); } else { alert('Completa todos los campos'); }
                return;
            }
            var auth = getAuth(); if(!auth){ window.location.href='login.php'; return; }
            var list = getHistorico();
            var info = ((data[carrera]||[]).find(function(a){ return a.nombre===asignatura; })) || null;
            var item = { id: 'req-'+Date.now()+'-'+Math.floor(Math.random()*1000), email: auth.email, periodo: periodo, carrera: carrera, asignatura: asignatura, estado: 'Pendiente', fecha: new Date().toISOString().slice(0,10) };
            if(info){ item.detalle = { vigente: info.vigente, inscrito: info.inscrito, calificaciones: info.calificaciones, asistencias: info.asistencias, estadoCurso: info.estado }; }
            list.push(item);
            setHistorico(list);
            renderHistorico();
            if(window.Swal){ Swal.fire({icon:'success',title:'Solicitud creada',text:'Tu solicitud quedó como Pendiente'}); } else { alert('Solicitud creada'); }
            document.getElementById('retiro-form').reset();
            document.getElementById('info-asignatura').classList.add('d-none');
        });

        seedDemo();
        renderHistorico();
    })();
    </script>
</body>
</html>
