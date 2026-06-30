**Tiempo empleado para diseño y ejecución de pruebas**: 3 horas

<h3><strong>PRUEBA 1: Creación de Simulación (POST) - PRUEBA A EJECUTAR</strong></h3>
<ul>
<li node="[object Object]"><strong>Tipo</strong>: Operación de cálculo y generación de ID</li>
<li node="[object Object]"><strong>Endpoint</strong>: <code node="[object Object]">http://localhost:3000/api/simulacion</code></li>
<li node="[object Object]"><strong>Método</strong>: POST</li>
<li node="[object Object]"><strong>Usuarios concurrentes</strong>: 50</li>
<li node="[object Object]"><strong>Ramp-up</strong>: 10 segundos</li>
<li node="[object Object]"><strong>Duración total</strong>: 30 segundos</li>
<li node="[object Object]"><strong>Body (JSON)</strong>:

```
{
  "monto": 1000000,
  "plazo": 60,
  "taza": 8.5
}
```

</li>
<li node="[object Object]"><strong>Resultado esperado</strong>: Response time &lt; 800ms</li>
<li node="[object Object]"><strong>Razón</strong>: Endpoint real, genera IDs únicos, es la HU01 del proyecto</li>
</ul>

### PRUEBA 2: Consulta de Solicitudes (GET con filtros)
- **Tipo**: Operación de lectura con lógica de negocio
- **Endpoint**: ``http://localhost:3000/api/solicitudes``
- **Método**: GET
- **Usuarios concurrentes**: 75
- **Ramp-up**: 10 segundos
- **Duración total**: 30 segundos
- **Query Parameters**: ``?estado=pendiente&limit=10``
- **Resultado esperado**: Response time < 600ms
- **Razón de esta prueba**:
1. GET vs POST: Diferente tipo de operación
2. Lectura de BD: Consulta datos, no crea
3. Filtros: WHERE clause con parámetros
4. Límite de resultados: Simula paginación
5. Carga intermedia: 75 usuarios entre Prueba 1 (50) y Prueba 3 (100)
6. Caso de uso real: Dashboard que lista solicitudes, múltiples usuarios consultando simultáneamente

</ul>
<h3><strong>PRUEBA 3: Login (POST)</strong></h3>
<ul>
<li node="[object Object]"><strong>Tipo</strong>: Operación de autenticación crítica</li>
<li node="[object Object]"><strong>Endpoint</strong>: <code node="[object Object]">http://localhost:4001/auth/login</code></li>
<li node="[object Object]"><strong>Método</strong>: POST</li>
<li node="[object Object]"><strong>Usuarios concurrentes</strong>: 100</li>
<li node="[object Object]"><strong>Ramp-up</strong>: 10 segundos</li>
<li node="[object Object]"><strong>Duración total</strong>: 30 segundos</li>
<li node="[object Object]"><strong>Body (JSON)</strong> - Se necesitan credenciales válidas de un usuario en la BD:

```
{
  "email": "usuario@example.com",
  "password": "passwordReal123"
}
```

<li node="[object Object]"><strong>Resultado esperado</strong>: Response time &lt; 1000ms</li>
<li node="[object Object]"><strong>Razón</strong>: Stress test de autenticación bajo carga</li>
</ul>

<hr>

<h2>Ejecución Prueba 1</h2>

El archivo se encuentra en [/loadtests/prueba1_creacion_simulacion.jmx](https://github.com/ShadierPrune/GRUPO12-2026-PROYINF/blob/main/loadtests/prueba1_creacion_simulacion.jmx), los pasos para generarlo fueron:

<h3><strong>Crea el Test Plan en JMeter</strong></h3>
<ol>
<li node="[object Object]">Hacer click derecho en <strong>Test Plan</strong></li>
<li node="[object Object]">Add → Threads (Users) → Thread Group</li>
<li node="[object Object]">Configurar:</li>
</ol>

<table>
 <tr>
    <th align="center">Campo</th>
    <th align="center">Valor</th>
  </tr>

 <tr>
 <td align="center"> Name</td>
 <td align="center"> Prueba 1: 50 usuarios - Creación Simulación</td>
 </tr>

 <tr>
 <td align="center"> Number of Threads (users)</td>
 <td align="center"> 50</td>
 </tr>

 <tr>
 <td align="center"> Ramp-up period (seconds)</td>
 <td align="center"> 10</td>
 </tr>

 <tr>
 <td align="center"> Loop Count</td>
 <td align="center"> 1</td>
 </tr>

 <tr>
 <td align="center">Duration (seconds)</td>
 <td align="center"> 30</td>
 </tr>
</table>

<h3><strong>Añadir el HTTP Request</strong></h3>

<ol>
<li node="[object Object]">Hacer click derecho en <strong>Thread Group</strong></li>
<li node="[object Object]">Add → Sampler → HTTP Request</li>
<li node="[object Object]">Configurar exactamente así:</li>
</ol>

<table>
<tr>
<th align="center"> Campo</th>
<th align="center"> Valor</th>
</tr>

<tr>
<td align="center">Name</td>
<td align="center">POST /api/simulacion</td>
</tr>

<tr>
<td align="center">Server Name or IP</td>
<td align="center">localhost</td>
</tr>

<tr>
<td align="center">Port Number</td>
<td align="center">3000</td>
</tr>

<tr>
<td align="center">Protocol</td>
<td align="center">http</td>
</tr>

<tr>
<td align="center">Path</td>
<td align="center">/api/simulacion</td>
</tr>

<tr>
<td align="center">Method</td>
<td align="center">POST</td>
</tr>
</table>

<p><strong>Para el Body Data (JSON):</strong></p>
<ul>
<li node="[object Object]">Haz clic en la pestaña que dice "Body Data"</li>
<li node="[object Object]">Copia y pega exactamente esto:</li>
</ul>
<figure class="CodeBlock-module__container___ry3V CodeBlock-module__assistive__UAWB2" aria-labelledby="_r_ei_"><div class="CodeBlock-module__header__tJzrz"><span style="background-color: rgb(41, 41, 41);" class="LanguageDot-module__languageDot__WZEoH"></span><span id="_r_ei_" class="CodeBlock-module__languageName__iQIeg">JSON</span></div><div class="CodeBlock-module__copyContainer__eNjNy"><div class="CodeBlock-module__copyContent__qV51h"></div></div><div class="CodeBlock-module__codeContainer___2Otq"><pre class="CodeBlock-module__code__N23o9" tabindex="0"><code class=""><span class="hljs-punctuation" node="[object Object]">{</span><span class="hljs-attr" node="[object Object]">"monto"</span><span class="hljs-punctuation" node="[object Object]">:</span> <span class="hljs-number" node="[object Object]">1000000</span><span class="hljs-punctuation" node="[object Object]">,</span> <span class="hljs-attr" node="[object Object]">"plazo"</span><span class="hljs-punctuation" node="[object Object]">:</span> <span class="hljs-number" node="[object Object]">60</span><span class="hljs-punctuation" node="[object Object]">,</span> <span class="hljs-attr" node="[object Object]">"taza"</span><span class="hljs-punctuation" node="[object Object]">:</span> <span class="hljs-number" node="[object Object]">8.5</span><span class="hljs-punctuation" node="[object Object]">}</span>
</code></pre></div></figure>
<p><strong>Para los Headers:</strong></p>
<ul>
<li node="[object Object]">Hacer click derecho en HTTP Request → Add → Config Element → HTTP Header Manager</li>
<li node="[object Object]">Agregar un header:
<ul>
<li node="[object Object]">Name: <code node="[object Object]">Content-Type</code></li>
<li node="[object Object]">Value: <code node="[object Object]">application/json</code></li>
</ul>
</li>
</ul>
<h3><strong>Añadir Listeners</strong></h3>
<p>Hacer click derecho en HTTP Request y agregar:</p>
<ol>
<li node="[object Object]">Add → Listener → Response Time Graph</li>
<li node="[object Object]">Add → Listener → Summary Report</li>
<li node="[object Object]">Add → Listener → View Results Tree</li>
</ol>
<h3><strong>Guardar</strong></h3>
<p>File → Save As → <code node="[object Object]">loadtests/prueba1_creacion_simulacion.jmx</code></p>
<h3><strong>Ejecutar</strong></h3>

Para ejecutar la prueba:

```
jmeter -n -t loadtests/prueba1_creacion_simulaciones.jmx \
  -l loadtests/resultados1.jtl \
  -j loadtests/log1.txt
```

Para generar un html de los resultados:

```
jmeter -g loadtests/resultados1.jtl -o loadtests/reporte1_html
```

Los resultados se pueden ver en [/loadtests/reporte1_html/index.html](https://github.com/ShadierPrune/GRUPO12-2026-PROYINF/blob/main/loadtests/reporte1_html/index.html)

## Conclusión Prueba 1: Creación de Simulación

**Resultado: 100% de éxito - Objetivo alcanzado**: Tiempo de respuesta promedio 17.78 ms, con el 100% de las respuestas menores 100 ms

<img height="300" alt="image" src="https://github.com/user-attachments/assets/de916528-75b7-4ea1-b093-82491d58f26c" />


### ¿Por qué funciona tan bien?

La API de simulación **no tiene dependencias externas críticas**:

1. **Cálculo puro sin I/O**: Solo operaciones aritméticas en memoria (tasas de interés, cuotas)
2. **Microservicio stateless**: Cada request es independiente, sin contención de recursos
3. **Payload pequeño**: Solo 3 parámetros JSON (monto, plazo, tasa)
4. **Generación de ID eficiente**: `Math.random()` + timestamp es O(1)

### Factores que contribuyen al éxito

- **Node.js Event Loop**: Procesa requests no-bloqueantes eficientemente
- **Express middleware**: Muy optimizado para aplicaciones simples
- **Sin contención**: No hay locks de BD, no hay conexiones agotadas
- **Carga manejable**: 50 usuarios concurrentes es bajo-moderado para este tipo de API

### Implicaciones

Este resultado **demuestra que la API es robusta para su caso de uso**. Si la lógica de negocio es más compleja en el futuro (calculos más complejos, uso de datos de la BD para calculos, etc), los tiempos de respuesta aumentarán y podrían no cumplir el objetivo.

**Este es un buen punto de referencia (baseline)** para futuras optimizaciones.