---
title: "Lección 1: Instala la aplicación GitHub Copilot"
description: "Instala la aplicación GitHub Copilot, conecta el repositorio creado a partir de la plantilla, familiarízate con el espacio de trabajo y prueba un chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación GitHub Copilot][about-copilot-app]** es una aplicación de escritorio para el desarrollo dirigido por agentes. Está basada en GitHub Copilot CLI y se integra de forma nativa con GitHub, por lo que los repositorios, las ramas y los procesos de CI funcionan desde el principio. Está diseñada para flujos de trabajo en los que diriges varios agentes en paralelo —cada uno en su propio espacio de trabajo aislado— en lugar de hacer todo el trabajo tú, y automatizas tareas repetitivas. Ya has instalado Node.js y preparado tu copia del proyecto; ahora instalarás la aplicación y conectarás el repositorio.

En esta lección:

- instalarás la aplicación GitHub Copilot e iniciarás sesión.
- añadirás el proyecto a la aplicación desde su repositorio de GitHub.
- te familiarizarás con el espacio de trabajo y el backlog que ha creado la plantilla.
- probarás un chat rápido para conocer mejor la aplicación.

## Escenario

Tu equipo está adoptando agentes de IA para abordar un backlog cada vez mayor. La aplicación Copilot proporciona un lugar central para dirigir ese trabajo: seleccionar incidencias, ejecutar agentes, revisar cambios y combinar solicitudes de incorporación de cambios. En esta lección instalarás y conectarás la aplicación, y aprenderás a iniciar una conversación sobre el proyecto.

> [!NOTE]
> Necesitas un plan de Copilot que cumpla los requisitos: Copilot Free, Copilot Student o cualquier plan de pago (Pro, Pro+, Business o Enterprise). Si utilizas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**.

## Instala y configura la aplicación GitHub Copilot

Para utilizar la aplicación GitHub Copilot, primero tienes que instalarla. Hay versiones para Windows, macOS y Linux. Instalemos la aplicación, autentiquémonos y añadamos el repositorio Tailspin Toys.

1. En un navegador, abre la [página de la aplicación GitHub Copilot][download-app].
2. Descarga la aplicación para tu plataforma e instálala siguiendo las instrucciones de la página.
3. Abre la aplicación después de instalarla.
4. Selecciona **Sign in to GitHub** y sigue las instrucciones para iniciar sesión con una cuenta de GitHub.com o GHE.com. Si utilizas GitHub Enterprise Cloud con residencia de datos, selecciona **GitHub Enterprise Cloud** y escribe el nombre de host `*.ghe.com` cuando se te solicite.

   Si utilizas GitHub Enterprise Server, primero completa la incorporación con tu cuenta en la nube. Después, abre **Settings**, selecciona **Accounts**, selecciona **Add account** y elige **GitHub Enterprise Server**. Sigue las instrucciones para autorizar la aplicación en el navegador, tal como se describe en la [guía de inicio de sesión de Enterprise Server][ghes-sign-in].

5. Si durante la configuración se te pide que selecciones un repositorio, selecciona el repositorio Tailspin Toys que has creado a partir de la plantilla. También puedes omitir este paso y añadir el proyecto después.
6. Cuando se te solicite, elige un tema y termina la configuración.
7. Busca el repositorio en **Sessions**, en la barra lateral. Si ya aparece en la lista, no hace falta volver a añadirlo.
8. Si el repositorio aún no está conectado, selecciona **+** junto a **Sessions** para crear una sesión y, después, selecciona **Add GitHub repository**. Indica el propietario y el nombre del repositorio que anotaste en la lección de requisitos previos.
9. Comprueba que el repositorio aparezca en la barra lateral. En el diseño utilizado aquí, las carpetas de repositorio, como `tailspin-toys`, están agrupadas en **Sessions**, y cada repositorio contiene sus sesiones.

## Familiarízate con el espacio de trabajo

Cuando el proyecto esté conectado, dedica un momento a conocer la interfaz. La aplicación organiza sus funciones en varias áreas de la barra lateral:

- **New**: permite iniciar una sesión de chat nueva con Copilot.
- **Pull requests**: muestra las solicitudes de incorporación de cambios mediante la integración nativa con GitHub. Desde aquí puedes explorarlas y filtrarlas, comprobar el estado de CI y revisarlas sin salir de la aplicación.
- **Issues**: muestra las incidencias de la misma forma. Puedes explorarlas, filtrarlas e iniciar una sesión desde una incidencia.
- **Automations**: tareas de agente guardadas que se ejecutan según una programación o cuando se solicitan. Son útiles para gestionar listas de tareas pendientes, el mantenimiento periódico del proyecto u otras tareas rutinarias. El repaso las menciona como paso siguiente, no como otro ejercicio del taller.
- **Customize**: permite añadir funciones a la aplicación Copilot mediante servidores MCP, complementos, habilidades y otros componentes. La utilizarás para configurar Playwright MCP.
- **Chats**: conversaciones breves para consultas y lluvia de ideas que no necesitan una rama ni un espacio de trabajo propio. Esta sección aparece después de iniciar el primer chat. Si aún no aparece, selecciona **+** junto a **Sessions** para iniciar un chat.
- **Sessions**: agrupa las carpetas de repositorios y sus sesiones de agente. Selecciona un repositorio, como `tailspin-toys`, para abrir su vista, o selecciona una sesión debajo para volver a esa conversación. Cada sesión se ejecuta en su propio espacio de trabajo aislado, así que puedes ejecutar varias a la vez sin que sus cambios interfieran. Iniciarás la primera sesión cuando añadas las valoraciones por estrellas.

Explorarás el espacio de trabajo a medida que avances en el taller.

> [!TIP]
> Si tienes dudas, pregunta a Copilot. Si no sabes cómo hacer algo o si es posible, puede orientarte.

### Encuentra el backlog creado de antemano

Es probable que todos los proyectos tengan un backlog, y Tailspin Toys no es una excepción. Exploremos el backlog que se creó al crear la plantilla.

1. En **Sessions**, en la barra lateral, selecciona la carpeta del repositorio Tailspin Toys, no una sesión individual. Después, selecciona **Issues** en la navegación superior del repositorio.
2. Busca estas incidencias por título; no des por hecho que tienen un número determinado:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecciona una incidencia para leer sus detalles. Cada incidencia también permite iniciar una sesión de agente. Empezarás por la incidencia de filtrado después de realizar un primer cambio sencillo.

> [!NOTE]
> Las listas de **Issues** y **Pull requests** se filtran automáticamente para mostrar solo los elementos de los repositorios que has añadido a la aplicación Copilot. Si quieres ver elementos de otros repositorios, añádelos a la aplicación.

## Prueba un chat rápido

Una buena forma de familiarizarte con la aplicación es utilizarla para aprender sobre la propia aplicación. Un **chat rápido** es ideal para ello: permite hacer una pregunta o proponer ideas sin crear una rama o un worktree, por lo que es perfecto para consultas breves que no necesitan una sesión.

1. En la barra lateral, selecciona **+** junto a **Chats** para abrir un chat nuevo. Si **Chats** aún no aparece, selecciona **+** junto a **Sessions** para iniciar tu primer chat; después aparecerá **Chats**.
2. Pregunta cómo funcionan las sesiones de la aplicación:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Lee la respuesta en la vista de conversación. Verás que cada sesión se ejecuta en su propio worktree de Git aislado, lo que te permite ejecutar varios agentes en paralelo sin que sus cambios interfieran. Puedes continuar la conversación o iniciar un chat nuevo en cualquier momento.

## Resumen y siguientes pasos

¡Enhorabuena! Has instalado la aplicación GitHub Copilot, conectado el proyecto y explorado el espacio de trabajo. Has aprendido a:

- instalar la aplicación e iniciar sesión en GitHub.
- añadir un proyecto desde su repositorio de GitHub.
- familiarizarte con el espacio de trabajo y encontrar el backlog en **Issues**.
- utilizar un chat rápido para hacer una consulta breve.

A continuación, [iniciarás tu primera sesión de agente][next-lesson] y la utilizarás para mostrar las valoraciones por estrellas en las tarjetas de juegos.

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Introducción a la aplicación GitHub Copilot][getting-started]
- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
