# Propósito
* Evaluar los cambios que van a ingresarse al Sistema de Control de Configuración
* Mantener integrada la solución potencial

# Criterios de entrada
* Solicitud de cambio con los datos completos

# Tabla de especificación
<table>
    <thead>
        <tr>
            <td>
                <h3>Fase</h3>
            </td>
            <td>
                <h3>Pasos</h3>
            </td>
            <td>
                <h3>P.A.</h3>
            </td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                1.- Evaluación
            </td>
            <td>
                <ul>
                    <li>Leer contenido de la solicitud</li>
                    <li>Ejecutar pruebas de integración pertinentes (<a href="https://docs.google.com/document/d/1eEnn6cBLEWifR0ao0WW4geenvo1dE6Sz1JzpbophxIk/edit">pruebas a realizar antes de integrar</a>)</li>
                    <li>Revisar que las dependencias de los cambios se hayan resuelto adecuadamente</li>
                    <li>Si es necesario (si surgió algún problema), terminar el proceso y documentar las razones de rechazo en la solicitud de cambio. También cambiar el estado de la solicitud de cambio a rechazada.</li>
                </ul>
            </td>
            <td>
                CM2.1
            </td>
        </tr>
        <tr>
            <td>
                2.- Análisis
            </td>
            <td>
                <ul>
                    <li>
			Revisar impacto del cambio
			    <ul>
				<li>Revisar riesgos: Seguir <a href="">proceso de monitoreo de riesgos</a></li>
				<li>Revisar alcance: Revisar que no se agreguen work items que no se puedan realizar en tiempo y costo</li>
				<li>Revisar dirección: Revisar los objetivos del proyecto y verificar que el cambio se apegue a ellos</li>
			    </ul>
		    </li>
                    <li>Si es necesario, terminar el proceso y documentar las razones de rechazo en la solicitud de cambio. También cambiar el estado de la solicitud de cambio a rechazada.</li>
                </ul>
            </td>
            <td>
                CM2.1
            </td>
        </tr>
        <tr>
            <td>3.- Integración</td>
            <td>
                <ul>
                    <li>Cambiar el estado de la solicitud de cambio a aprobado</li>
                    <li>Integrar los cambios con el resto de los elementos del nivel de control correspondiente</li>
                </ul>
            </td>
            <td>CM2.1</td>
        </tr>
    </tbody>
</table>

# Resultado
* Integración con los demás elementos del Sistema de Control de Configuración
* Registro de la aceptación / rechazo del cambio