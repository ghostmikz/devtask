# DevTask

A desktop project management app with a kanban board. Java Swing client, Java socket server and MySQL.

The code folders and packages use the project's earlier name, MongolUp.

## Features

- Projects with members, sprints and custom board columns
- Tasks with priority, assignees, labels, comments and file attachments
- My Tasks page with active, done and overdue filters
- Reports page
- Server pushes updates to connected clients
- Mongolian and English interface

## Built with

Java 17, Swing with FlatLaf, JFreeChart, jBCrypt, TCP sockets and MySQL.

## Run

Needs JDK 17, MySQL and NetBeans.

1. The libraries are not in the repo. Add these files:
   - `MongolUp-Client/lib/`: `flatlaf.jar`, `jfreechart.jar`, `jbcrypt.jar`
   - `MongolUp-Server/lib/`: `mysql-connector.jar`, `jbcrypt.jar`
2. Create the database:
   ```bash
   mysql -u root -p < MongolUp-Server/src/schema.sql
   ```
3. Set your MySQL user and password in `MongolUp-Server/src/server.properties`.
4. Open both folders in NetBeans. Run `MongolUp-Server` first, then `MongolUp-Client`.
5. Register an account on the login screen.

The client connects to `localhost:9090`. To use another machine, change `server.host` in `MongolUp-Client/src/client.properties`.
