# Propósito
* Modificar baselines
* Tener una versión estable del trabajo del proyecto
* Poder recuperar versiones anteriores

# Criterios de entrada
* Solicitud de cambio con los datos adecuados (<a href="https://github.com/impulse-semestrei/IMPULSE/wiki/DEP25-Uso-de-git-para-hacer-peticiones-de-cambios-(V1.0)">proceso para hacer solicitudes de cambio (pull request)</a>)
* Disponibilidad de todos los miembros del CCB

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
                <h3>P.A</h3>
            </td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                1.- Revisión
            </td>
            <td>
                <ul>
                     <li>Revisar que la solicitud de cambio tenga los datos adecuados</li>
                     <li>Obtener lista de cambios a realizar</li>
                        <li>
                            Por cada elemento de la lista:
                            <ul>
                                <li>Comprobar que haya sido probados y aprobados</li>
                                <li>Revisar que las dependencias entre cambios se hayan resuelto adecuadamente</li>
                            </ul>
                        </li>
                        <li>Comprobar los resultados de las pruebas de integración</li>
                        <li>Revisar cambios con los stakeholders relevantes si es necesario</li>
                </ul>
            </td>
            <td>
                CM1.3
            </td>
        </tr>
        <tr>
            <td>2.- Discusión</td>
            <td>
                <ul>
                    <li>Exponer argumentos a favor y en contra del cambio</li>
                </ul>
            </td>
            <td>CM1.3</td>
        </tr>
        <tr>
            <td>3.- Aceptación</td>
            <td>
                    <ul>
                        <li>Votar el cambio</li>
                        <li>Si la votación fue unánime, el cambio se aprueba. De lo contrario, se documenta en la solicitud de cambio las razones por las que los cambios se rechazaron y se cambia el status de la solicitud (el cambio de status solo se realiza en este paso si se rechazaron los cambios)</li>
                    </ul>
            </td>
            <td>CM1.3</td>
        </tr>
        <tr>
            <td>4.- Rezalizar el cambio</td>
            <td>
                <ul>
                    <li>Integrar cambios con la línea base (<a href="">link?</a>)</li>
                    <li>Cambiar el status de la solicitud de cambio</li>
                    <li>Hacer pruebas necesarias (<a href="">pruebas en ambiente de producción</a>)</li>
                </ul>
            </td>
            <td>
                CM1.3
            </td>
        </tr>
    </tbody>
</table>

# Resultado
* Cambios en la baseline
* Registro de la aceptación / rechazo del cambio (status del pull request)