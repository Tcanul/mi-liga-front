<template>
  <div class="public-container">
    <!-- Barra superior de navegación -->
    <header class="public-header">
      <div class="header-brand">
        <span class="logo-icon">⚽</span>
        <span class="brand-title">Mi Liga de Fútbol</span>
      </div>
      <div class="header-actions">
        <router-link to="/login" class="btn-login">
          Iniciar Sesión
        </router-link>
      </div>
    </header>

    <!-- Contenido Principal -->
    <main class="main-content">
      <div class="page-title-container">
        <h1>Tabla General de Posiciones</h1>
        <p>Selecciona una liga para consultar las estadísticas actualizadas del torneo.</p>
      </div>

      <!-- Selector de Ligas -->
      <div class="selector-container">
        <label for="liga-select">Seleccionar Torneo / Liga:</label>
        <select 
          id="liga-select" 
          v-model="ligaSeleccionadaId" 
          @change="cambiarLiga"
        >
          <option value="" disabled>-- Elige una liga --</option>
          <option v-for="liga in ligas" :key="liga._id || liga.id" :value="liga._id || liga.id">
            {{ liga.nombre }}
          </option>
        </select>
      </div>

      <!-- Tabla de Posiciones -->
      <div class="table-card">
        <div class="table-responsive">
          <table class="ranking-table">
            <thead>
              <tr>
                <th class="text-center">Pos</th>
                <th>Equipo</th>
                <th class="text-center">JJ</th>
                <th class="text-center">JG</th>
                <th class="text-center">JE</th>
                <th class="text-center">JP</th>
                <th class="text-center">Pts Extra</th>
                <th class="text-center">Faltas</th>
                <th class="text-center">GF</th>                
                <th class="text-center">GC</th>
                <th class="text-center">DIF</th>
                <th class="text-center pts-col">Pts</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(equipo, index) in tablaPosiciones" :key="equipo._id || equipo.id || index">
                <td class="text-center fw-bold">
                  <span class="pos-badge" :class="{'pos-top': index < 3}">{{ index + 1 }}</span>
                </td>
                <td class="team-cell">
                  <div class="team-info">
                    <span 
                      v-if="equipo.logo" 
                      class="team-logo" 
                      :style="{ backgroundImage: `url(${equipo.logo})` }"
                    ></span>
                    <span v-else class="team-logo-placeholder">⚽</span>
                    <span class="team-name">{{ equipo.nombre }}</span>
                  </div>
                </td>
                <td class="text-center">{{ equipo.jj }}</td>
                <td class="text-center">{{ equipo.jg }}</td>
                <td class="text-center">{{ equipo.je }}</td>
                <td class="text-center">{{ equipo.jp }}</td>
                <td class="text-center">{{ equipo.ptsExtras }}</td>
                <td class="text-center">{{ equipo.faltas }}</td>
                <td class="text-center">{{ equipo.gf }}</td>                
                <td class="text-center">{{ equipo.gc }}</td>
                <td class="text-center fw-bold" :class="equipo.dg >= 0 ? 'text-positive' : 'text-negative'">
                  {{ equipo.dg > 0 ? `+${equipo.dg}` : equipo.dg }}
                </td>
                <td class="text-center pts-val">{{ equipo.pts }}</td>
              </tr>
              <tr v-if="cargando">
                <td colspan="12" class="state-message">
                  <div class="spinner"></div>
                  Cargando estadísticas...
                </td>
              </tr>
              <tr v-else-if="tablaPosiciones.length === 0">
                <td colspan="12" class="state-message">
                  No hay equipos registrados en esta liga.
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      

      <!-- 🗓️ SECCIÓN DE ROL DE JUEGOS / PARTIDOS (LISTADO ESTRUCTURADO POR JORNADA) -->
      <div class="rol-public-section">
        <div class="rol-header-bar">
          <h3>🗓️ Rol de Partidos por Jornada</h3>
          <div class="jornada-public-selector">
            <label for="jornada-select">Jornada:</label>
            <select id="jornada-select" v-model.number="jornadaSeleccionada" @change="cargarPartidosJornada">
              <option v-for="j in 30" :key="j" :value="j">Jornada {{ j }}</option>
            </select>
          </div>
        </div>

        <div v-if="cargandoPartidos" class="state-message">
          <div class="spinner"></div>
          Cargando partidos de la jornada...
        </div>

        <div v-else-if="partidosJornada.length === 0" class="state-message">
          No hay partidos programados para la Jornada {{ jornadaSeleccionada }}.
        </div>

        <div v-else class="table-responsive rol-list-wrapper">
          <table class="rol-list-table">
            <thead>
              <tr>
                <th class="text-right">Equipo Local</th>
                <th class="text-center">Marcador</th>
                <th class="text-center">VS</th>
                <th class="text-center">Marcador</th>
                <th class="text-left">Equipo Visitante</th>
                <th class="text-center">Fecha</th>
                <th class="text-center">Hora</th>
                <th class="text-center">Estatus</th>
              </tr>
            </thead>
            <tbody>
              <template v-for="partido in partidosJornada" :key="partido._id">
                <!-- Fila si es un registro de descanso -->
                <tr v-if="partido.equipoDescansa" class="rol-descanso-row">
                  <td colspan="8" class="text-center">
                    <span class="icon-descanso-inline">☕</span>
                    Descansa en esta jornada: <strong>{{ partido.equipoDescansa.nombre || 'Equipo' }}</strong>
                  </td>
                </tr>

                <!-- Fila de Partido Normal (8 columnas) -->
                <tr v-else class="rol-match-row">
                  <!-- Columna 1: Equipo 1 (Local) -->
                  <td class="rol-team-cell local">
                    <div class="rol-team-wrapper local">
                      <span class="match-team-name" :title="partido.equipoLocal?.nombre">
                        {{ partido.equipoLocal?.nombre || 'Local' }}
                      </span>
                      <span 
                        v-if="partido.equipoLocal?.logo" 
                        class="match-team-logo" 
                        :style="{ backgroundImage: `url(${partido.equipoLocal.logo})` }"
                      ></span>
                      <span v-else class="match-logo-placeholder">⚽</span>
                    </div>
                  </td>

                  <!-- Columna 2: Marcador Local -->
                  <td class="text-center">
                    <span class="match-score">{{ partido.golesLocal ?? 0 }}</span>
                  </td>

                  <!-- Columna 3: Versus -->
                  <td class="text-center">
                    <span class="vs-badge-public">VS</span>
                  </td>

                  <!-- Columna 4: Marcador Visitante -->
                  <td class="text-center">
                    <span class="match-score">{{ partido.golesVisitante ?? 0 }}</span>
                  </td>

                  <!-- Columna 5: Equipo 2 (Visitante) -->
                  <td class="rol-team-cell visitante">
                    <div class="rol-team-wrapper visitante">
                      <span 
                        v-if="partido.equipoVisitante?.logo" 
                        class="match-team-logo" 
                        :style="{ backgroundImage: `url(${partido.equipoVisitante.logo})` }"
                      ></span>
                      <span v-else class="match-logo-placeholder">⚽</span>
                      <span class="match-team-name" :title="partido.equipoVisitante?.nombre">
                        {{ partido.equipoVisitante?.nombre || 'Visitante' }}
                      </span>
                    </div>
                  </td>

                  <!-- Columna 6: Fecha -->
                  <td class="text-center rol-meta-cell">
                    📅 {{ partido.fecha || 'S/F' }}
                  </td>

                  <!-- Columna 7: Hora -->
                  <td class="text-center rol-meta-cell">
                    ⏰ {{ partido.hora || 'S/H' }}
                  </td>

                  <!-- Columna 8: Estatus del partido -->
                  <td class="text-center">
                    <span :class="['partido-estatus-pill', partido.estatus || 'pendiente']">
                      {{ (partido.estatus || 'pendiente').toUpperCase() }}
                    </span>
                  </td>
                </tr>
              </template>
            </tbody>
          </table>
        </div>
      </div>

      <!-- 📢 SECCIÓN DE AVISOS ACTIVOS DE LA LIGA -->
      <div v-if="avisosActivos.length > 0" class="avisos-public-section">
        <h3 class="avisos-section-title">📢 Avisos Oficiales del Torneo</h3>
        <div class="avisos-grid-public">
          <div v-for="aviso in avisosActivos" :key="aviso._id" class="aviso-public-card">
            <div class="aviso-card-date">
              <span>📅 {{ new Date(aviso.createdAt).toLocaleDateString() }}</span>
            </div>
            <div class="aviso-card-text">
              <p>{{ aviso.texto }}</p>
            </div>
            <div v-if="aviso.texto && aviso.texto.length > 120" class="aviso-card-action">
              <button class="btn-leer-mas" @click="abrirPopupAviso(aviso)">Ver completo</button>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- 🪟 POPUP / MODAL PARA AVISOS EXTENSOS -->
    <div v-if="modalAvisoAbierto" class="modal-overlay-public" @click.self="cerrarPopupAviso">
      <div class="modal-content-public">
        <div class="modal-header-public">
          <h3>📢 Aviso Importante</h3>
          <button class="close-btn-public" @click="cerrarPopupAviso">&times;</button>
        </div>
        <div class="modal-body-public">
          <p>{{ avisoSeleccionado?.texto }}</p>
        </div>
        <div class="modal-footer-public">
          <button class="btn-cerrar-popup" @click="cerrarPopupAviso">Cerrar</button>
        </div>
      </div>
    </div>

    <!-- Pie de página -->
    <footer class="public-footer">
      <p>Mi Liga de Fútbol &copy; 2026 - Todos los derechos reservados</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const API_URL = (import.meta.env.VITE_API_URL || 'http://localhost:4000').replace(/\/$/, '')

const ligas = ref([])
const ligaSeleccionadaId = ref('')
const equiposDeLiga = ref([])
const cargando = ref(false)

// Estados para los avisos públicos
const avisosLiga = ref([])
const modalAvisoAbierto = ref(false)
const avisoSeleccionado = ref(null)

// Estados para la sección de partidos / rol de juegos
const jornadaSeleccionada = ref(1)
const partidosJornada = ref([])
const cargandoPartidos = ref(false)

// Filtrar únicamente los avisos que estén activos (activo: true)
const avisosActivos = computed(() => {
  return avisosLiga.value.filter(a => a.activo === true)
})

// Función computada para ordenar y calcular los puntos y diferencia de goles
const tablaPosiciones = computed(() => {
  if (!equiposDeLiga.value || equiposDeLiga.value.length === 0) return []

  return [...equiposDeLiga.value].map(eq => {
    const jj = Number(eq.jj) || 0
    const jg = Number(eq.jg) || 0
    const je = Number(eq.je) || 0
    const jp = Number(eq.jp) || 0
    const faltas = Number(eq.faltas) || 0
    const gf = Number(eq.gf) || 0
    const gc = Number(eq.gc) || 0
    const ptsExtras = Number(eq.ptsExtras) || 0
    
    const dg = gf - gc
    const pts = (jg * 3) + (je * 1) + ptsExtras - faltas

    return { ...eq, jj, jg, je, jp, gf, gc, dg, ptsExtras, faltas, pts }
  }).sort((a, b) => {
    if (b.pts !== a.pts) return b.pts - a.pts
    if (b.dg !== a.dg) return b.dg - a.dg
    return b.gf - a.gf
  })
})

onMounted(async () => {
  cargando.value = true
  try {
    const resLigas = await fetch(`${API_URL}/api/ligas`)
    if (!resLigas.ok) throw new Error('Error al obtener las ligas')
    
    const dataLigas = await resLigas.json()
    ligas.value = Array.isArray(dataLigas) ? dataLigas : (dataLigas.ligas || dataLigas.data || [])

    if (ligas.value.length > 0) {
      const primeraLiga = ligas.value[0]
      ligaSeleccionadaId.value = primeraLiga._id || primeraLiga.id
      await cargarDatosLiga(ligaSeleccionadaId.value)
    }
  } catch (error) {
    console.error('Error al inicializar la vista pública:', error)
  } finally {
    cargando.value = false
  }
})

const cambiarLiga = async () => {
  if (!ligaSeleccionadaId.value) return
  jornadaSeleccionada.value = 1
  await cargarDatosLiga(ligaSeleccionadaId.value)
}

const cargarDatosLiga = async (ligaId) => {
  cargando.value = true
  try {
    await Promise.all([
      cargarEquiposDeLiga(ligaId),
      cargarAvisosPublicos(ligaId),
      cargarPartidosJornada()
    ])
  } catch (error) {
    console.error('Error al cargar datos de la liga:', error)
  } finally {
    cargando.value = false
  }
}

const cargarEquiposDeLiga = async (ligaId) => {
  const response = await fetch(`${API_URL}/api/ligas/${ligaId}/equipos`)
  if (!response.ok) throw new Error('Error al obtener los equipos de la liga')
  const data = await response.json()
  equiposDeLiga.value = Array.isArray(data) ? data : (data.equipos || data.data || [])
}

const cargarAvisosPublicos = async (ligaId) => {
  try {
    const response = await fetch(`${API_URL}/api/ligas/${ligaId}/avisos`)
    if (response.ok) {
      const data = await response.json()
      avisosLiga.value = Array.isArray(data) ? data : []
    } else {
      avisosLiga.value = []
    }
  } catch (error) {
    console.error('Error al obtener avisos públicos:', error)
    avisosLiga.value = []
  }
}

const cargarPartidosJornada = async () => {
  if (!ligaSeleccionadaId.value) return
  cargandoPartidos.value = true
  try {
    const response = await fetch(`${API_URL}/api/ligas/${ligaSeleccionadaId.value}/partidos?jornada=${jornadaSeleccionada.value}`)
    if (response.ok) {
      const data = await response.json()
      partidosJornada.value = Array.isArray(data) ? data : (data.partidos || data.data || [])
    } else {
      partidosJornada.value = []
    }
  } catch (error) {
    console.error('Error al cargar partidos de la jornada:', error)
    partidosJornada.value = []
  } finally {
    cargandoPartidos.value = false
  }
}

const abrirPopupAviso = (aviso) => {
  avisoSeleccionado.value = aviso
  modalAvisoAbierto.value = true
}

const cerrarPopupAviso = () => {
  modalAvisoAbierto.value = false
  avisoSeleccionado.value = null
}
</script>

<style scoped>
/* Estilos Generales */
.public-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  color: #f8fafc;
  display: flex;
  flex-direction: column;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

/* Header */
.public-header {
  background: rgba(15, 23, 42, 0.95);
  border-bottom: 1px solid #334155;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(8px);
}

.header-brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.logo-icon {
  font-size: 1.5rem;
}

.brand-title {
  font-size: 1.25rem;
  font-weight: 800;
  color: #34d399;
  letter-spacing: 0.5px;
}

.btn-login {
  background: #059669;
  color: white;
  padding: 0.6rem 1.2rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.9rem;
  text-decoration: none;
  transition: all 0.2s ease;
  box-shadow: 0 4px 12px rgba(5, 150, 105, 0.3);
}

.btn-login:hover {
  background: #047857;
  transform: translateY(-1px);
}

/* Main Content */
.main-content {
  flex: 1;
  max-width: 1050px;
  width: 100%;
  margin: 0 auto;
  padding: 2.5rem 1rem;
  box-sizing: border-box;
}

.page-title-container {
  text-align: center;
  margin-bottom: 2rem;
}

.page-title-container h1 {
  font-size: 2.2rem;
  font-weight: 800;
  color: #ffffff;
  margin: 0 0 0.5rem 0;
}

.page-title-container p {
  color: #94a3b8;
  font-size: 1rem;
  margin: 0;
}

/* Selector de Ligas */
.selector-container {
  max-width: 400px;
  margin: 0 auto 2rem auto;
  text-align: center;
}

.selector-container label {
  display: block;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #cbd5e1;
  margin-bottom: 0.5rem;
  letter-spacing: 0.5px;
}

.selector-container select {
  width: 100%;
  background: #1e293b;
  border: 2px solid #475569;
  color: white;
  padding: 0.75rem 1rem;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 600;
  outline: none;
  cursor: pointer;
  transition: all 0.2s;
}

.selector-container select:focus {
  border-color: #34d399;
  box-shadow: 0 0 0 3px rgba(52, 211, 153, 0.2);
}

/* 📢 ESTILOS DEL GRIDVIEW DE AVISOS */
.avisos-public-section {
  margin-top: 2rem;
  margin-bottom: 2.5rem;
}

.avisos-section-title {
  font-size: 1.15rem;
  font-weight: 700;
  color: #34d399;
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.avisos-grid-public {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1rem;
}

.aviso-public-card {
  background: rgba(30, 41, 59, 0.85);
  border: 1px solid #334155;
  border-left: 4px solid #34d399;
  border-radius: 12px;
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  transition: transform 0.2s ease;
}

.aviso-public-card:hover {
  transform: translateY(-2px);
}

.aviso-card-date {
  font-size: 0.75rem;
  color: #94a3b8;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.aviso-card-text p {
  color: #e2e8f0;
  font-size: 0.92rem;
  line-height: 1.5;
  margin: 0 0 0.75rem 0;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: normal;
}

.aviso-card-action {
  text-align: right;
  border-top: 1px solid #334155;
  padding-top: 0.6rem;
}

.btn-leer-mas {
  background: transparent;
  border: none;
  color: #34d399;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  padding: 0;
  transition: color 0.2s;
}

.btn-leer-mas:hover {
  color: #6ee7b7;
  text-decoration: underline;
}

/* 🗓️ ESTILOS DE LA SECCIÓN DE PARTIDOS / ROL DE JUEGOS (LISTA / TABLA) */
.rol-public-section {
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 16px;
  padding: 1.5rem;
  margin-top: 2.5rem;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.4);
}

.rol-header-bar {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 1.5rem;
  border-bottom: 1px solid #334155;
  padding-bottom: 1rem;
}

@media(min-width: 640px) {
  .rol-header-bar {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
  }
}

.rol-header-bar h3 {
  margin: 0;
  font-size: 1.25rem;
  color: #34d399;
}

.jornada-public-selector {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.jornada-public-selector label {
  font-size: 0.9rem;
  font-weight: 700;
  color: #cbd5e1;
}

.jornada-public-selector select {
  background: #0f172a;
  border: 1px solid #475569;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}

.rol-list-wrapper {
  border-radius: 12px;
  border: 1px solid #334155;
  background: rgba(15, 23, 42, 0.6);
}

.rol-list-table {
  width: 100%;
  border-collapse: collapse;
  white-space: nowrap;
}

.rol-list-table th {
  background: #0f172a;
  color: #94a3b8;
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 0.85rem 0.75rem;
  border-bottom: 2px solid #334155;
}

.rol-list-table td {
  padding: 0.85rem 0.75rem;
  border-bottom: 1px solid #334155;
  vertical-align: middle;
}

.rol-match-row:hover {
  background: rgba(52, 211, 153, 0.05);
}

.rol-list-table tbody tr:last-child td {
  border-bottom: none;
}

.rol-descanso-row {
  background: rgba(245, 158, 11, 0.08);
  color: #fbbf24;
  font-size: 0.9rem;
}

.icon-descanso-inline {
  margin-right: 0.4rem;
}

.rol-team-cell {
  min-width: 165px;
}

.rol-team-wrapper {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.rol-team-wrapper.local {
  justify-content: flex-end;
}

.rol-team-wrapper.visitante {
  justify-content: flex-start;
}

.match-team-logo {
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background-size: cover;
  background-position: center;
  background-color: #334155;
  flex-shrink: 0;
}

.match-logo-placeholder {
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: #334155;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.75rem;
  flex-shrink: 0;
}

.match-team-name {
  font-size: 0.9rem;
  font-weight: 600;
  color: #f1f5f9;
  max-width: 160px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.match-score {
  display: inline-block;
  min-width: 28px;
  background: #059669;
  color: white;
  padding: 0.2rem 0.55rem;
  border-radius: 6px;
  font-size: 0.95rem;
  font-weight: 800;
}

.vs-badge-public {
  font-size: 0.75rem;
  font-weight: 800;
  color: #94a3b8;
  background: #0f172a;
  padding: 0.2rem 0.45rem;
  border-radius: 4px;
  border: 1px solid #334155;
}

.rol-meta-cell {
  font-size: 0.85rem;
  color: #cbd5e1;
}

.partido-estatus-pill {
  font-size: 0.68rem;
  font-weight: 700;
  padding: 0.25rem 0.6rem;
  border-radius: 9999px;
  display: inline-block;
}

.partido-estatus-pill.pendiente { background: #fef3c7; color: #d97706; }
.partido-estatus-pill.completado { background: #d1fae5; color: #059669; }
.partido-estatus-pill.suspendido { background: #fee2e2; color: #dc2626; }

/* Tarjeta de la Tabla de Posiciones */
.table-card {
  background: #1e293b;
  border-radius: 16px;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.4);
  border: 1px solid #334155;
  overflow: hidden;
}

.table-responsive {
  overflow-x: auto;
}

.ranking-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
  white-space: nowrap;
}

.ranking-table th {
  background: #0f172a;
  color: #94a3b8;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 1rem 0.75rem;
  border-bottom: 2px solid #334155;
}

.ranking-table td {
  padding: 0.9rem 0.75rem;
  border-bottom: 1px solid #334155;
  font-size: 0.95rem;
  color: #e2e8f0;
}

.ranking-table tbody tr:hover {
  background: rgba(52, 211, 153, 0.04);
}

/* Detalles específicos de celdas */
.text-center { text-align: center; }
.text-right { text-align: right; }
.text-left { text-align: left; }
.fw-bold { font-weight: 700; }

.pos-badge {
  display: inline-block;
  width: 24px;
  height: 24px;
  line-height: 24px;
  border-radius: 50%;
  background: #334155;
  color: #cbd5e1;
  font-size: 0.8rem;
}

.pos-top {
  background: #059669;
  color: #ffffff;
  font-weight: bold;
}

.team-cell {
  min-width: 200px;
}

.team-info {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.team-logo {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background-size: cover;
  background-position: center;
  background-color: #334155;
  display: inline-block;
  flex-shrink: 0;
}

.team-logo-placeholder {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #334155;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.8rem;
  flex-shrink: 0;
}

.team-name {
  font-weight: 600;
  color: #f1f5f9;
}

.text-positive { color: #34d399; }
.text-negative { color: #f87171; }
.pts-col { color: #34d399 !important; }

.pts-val {
  font-weight: 800;
  color: #34d399;
  font-size: 1.05rem;
  background: rgba(52, 211, 153, 0.08);
}

/* 🪟 ESTILOS DEL POPUP / MODAL */
.modal-overlay-public {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.75);
  backdrop-filter: blur(5px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  padding: 1rem;
}

.modal-content-public {
  background: #1e293b;
  border: 1px solid #475569;
  border-radius: 16px;
  width: 100%;
  max-width: 500px;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5);
  overflow: hidden;
  animation: modalFadeIn 0.2s ease-out;
}

@keyframes modalFadeIn {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

.modal-header-public {
  background: #0f172a;
  padding: 1rem 1.25rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #334155;
}

.modal-header-public h3 {
  margin: 0;
  font-size: 1.1rem;
  color: #34d399;
}

.close-btn-public {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: #94a3b8;
  cursor: pointer;
}

.close-btn-public:hover {
  color: #ffffff;
}

.modal-body-public {
  padding: 1.5rem;
  max-height: 60vh;
  overflow-y: auto;
}

.modal-body-public p {
  margin: 0;
  color: #f8fafc;
  font-size: 1rem;
  line-height: 1.6;
  white-space: pre-line;
  word-break: break-word;
}

.modal-footer-public {
  background: #0f172a;
  padding: 0.75rem 1.25rem;
  display: flex;
  justify-content: flex-end;
  border-top: 1px solid #334155;
}

.btn-cerrar-popup {
  background: #334155;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-cerrar-popup:hover {
  background: #475569;
}

/* Estados de carga y vacío */
.state-message {
  text-align: center;
  padding: 3rem 1rem;
  color: #94a3b8;
  font-style: italic;
}

.spinner {
  width: 30px;
  height: 30px;
  border: 3px solid rgba(52, 211, 153, 0.2);
  border-top-color: #34d399;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  margin: 0 auto 0.75rem auto;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Footer */
.public-footer {
  background: #0f172a;
  border-top: 1px solid #334155;
  text-align: center;
  padding: 1.5rem;
  color: #64748b;
  font-size: 0.85rem;
}
</style>