# Take a Break App

O Take a Break App é uma aplicação desktop para gerir pedidos de folgas e ausências de colaboradores. Cada utilizador pode registar-se, iniciar sessão e submeter pedidos com datas e motivo. Algoritmos automáticos avaliam cada pedido segundo as regras aplicáveis e determinam a sua aprovação ou rejeição. Quando o pedido é aprovado, a aplicação calcula a remuneração associada. Os colaboradores podem consultar as ausências aprovadas.

## Funcionalidades

- Registo de colaboradores e autenticação.
- Submissão de pedidos de folga ou ausência com período e motivo.
- Consulta de ausências aprovadas e pesquisa de pedidos.
- Avaliação automática dos pedidos, com aprovação ou rejeição de acordo com regras de validação.
- Cálculo da remuneração associada aos pedidos aprovados.

## Tecnologias

- Java com interface gráfica Swing.
- SQLite para armazenamento local dos dados.
- JDBC para acesso à base de dados.
- JCalendar para seleção de datas.

## Estrutura do projeto

- `src/RegistoFolgas/`: código-fonte da aplicação desktop.
- `dist/lib/`: bibliotecas SQLite JDBC e JCalendar.
- `dist/data/AgendamentoFolgas.db`: base de dados inicial.
- `data/AgendamentoFolgas.db`: base de dados usada durante a execução; é criada a partir da base inicial na primeira execução.
- `build.bat` e `build.sh`: compilação da aplicação.
- `run.bat` e `run.sh`: compilação e arranque da aplicação.
- `deploy/`: scripts e notas de deploy remoto, separados da aplicação desktop.

## Requisitos

- JDK 17 ou superior.
- Windows CMD, PowerShell ou Git Bash.

As dependências SQLite JDBC e JCalendar já estão incluídas em `dist/lib/`.

## Compilar e executar

Na raiz do projeto, em Windows CMD ou PowerShell:

```bat
build.bat
run.bat
```

Ou, em Git Bash:

```bash
./build.sh
./run.sh
```

O script de execução compila os ficheiros Java, cria a pasta `data/` se necessário, copia a base de dados inicial na primeira execução e abre a janela de login.
