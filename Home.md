# Taller 2 (Laboratorio): Configuración de uso de Git y GitHub

## Actividades

En el presente repositorio realizar la siguientes tareas:

1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.
3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:

```
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
```
  Recuerde usar la sentencia

```java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
```

4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
5. Ejecutar el comando

```
git status
```
Analizar la salida en consola

6. Ejecutar el comando

```
git add .
```

7. Ejecutar el comando

```
git commit -a -m "primer commit"
```

8. Ejecutar el comando

```
git push
```
Es posible que deba usar el proceso de autenticación con el token (creado previamente)

9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

```
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
```

11. Ejecutar el comando

```
git add .
```
En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12. Ejecutar el comando

```
git commit -a -m "segundo commit"
```

13. Ejecutar el comando

```
git push
```

14. Verificar que el repositorio en su cuenta de github esté actualizado.

15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

```
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
```

17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
18. Ejecutar el comando

```
git status
```
Analizar la salida en consola

19. Ejecutar el comando

```
git add .
```

20. Ejecutar el comando

```
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
```

21. Ejecutar el comando

```
git push
```
22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.

23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub

* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:

```md
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
```
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.

24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.

25. Verificar la integración del Cambio

* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub

<img width="726" height="212" alt="image" src="https://github.com/user-attachments/assets/020607cf-1914-4a18-95ec-e92b7bda7a4a" />

<img width="719" height="302" alt="image" src="https://github.com/user-attachments/assets/f3da2737-7a1b-46b0-84b6-24a642af4986" />

<img width="719" height="263" alt="image" src="https://github.com/user-attachments/assets/1a8c3f9e-9482-4c76-854f-0b562018abc8" />

<img width="728" height="306" alt="image" src="https://github.com/user-attachments/assets/d196cf8a-4698-408e-a63f-f663a969a742" />

<img width="723" height="309" alt="image" src="https://github.com/user-attachments/assets/e76cff85-1ea6-46bc-b78e-2d42ffc6ce57" />

<img width="736" height="391" alt="image" src="https://github.com/user-attachments/assets/f61c73aa-3f58-437e-92ac-3d05593b0205" />

<img width="719" height="408" alt="image" src="https://github.com/user-attachments/assets/57151b19-5212-445b-9dcb-3fba230603b3" />

<img width="715" height="305" alt="image" src="https://github.com/user-attachments/assets/78d1d821-6490-41a2-8a76-423e2fe4797e" />

<img width="1691" height="949" alt="image" src="https://github.com/user-attachments/assets/a8e2bf93-f5e3-482b-be11-7fb30d3a9504" />

