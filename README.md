README
 · MD
GuardiA

Solução multi-módulo em .NET 10 (net10.0) voltada para segurança, verificação e monitoramento, com a proposta de um SOC (Security Operations Center) autônomo: monitoramento proativo, defesa ativa e blindagem de perímetro. A solução é organizada a partir de GuardiA.slnx e tem deploy em ambiente web (incluindo publicação no Render).

Sumário
Arquitetura e módulos da solução
Estrutura do repositório
Pré-requisitos do ambiente
Como executar localmente
Configuração
Banco de dados e armazenamento
Logs
Deploy no Render
Fluxo de trabalho com Git
Solução de problemas
Contribuição
Autor
Arquitetura e módulos da solução

A solução reúne quatro projetos principais e pastas complementares no repositório:

Módulo / Caminho	Responsabilidade	Observações operacionais
GuardiA.Web (GuardiA.Web/GuardiA.Web.csproj)	Interface e ponto de entrada web principal.	Roda em net10.0; sem referências diretas a outros .csproj ou pacotes NuGet próprios. Em execução local, sobe em http://localhost:5000.
GuardiA.API (GuardiA.API/GuardiA.API.csproj)	Camada de API, endpoints, persistência e logs.	Utiliza SQLite (guardia_vault.db), armazenamento em Storage/ (ex.: Storage/Clients, Storage/Credentials), wwwroot/ e Serilog para logs (logs/).
GuardiA.Admin (GuardiA.Admin/GuardiA.Admin.csproj)	Painel administrativo em Blazor.	Possui componentes em Components/, modelos em Models/, serviços em Services/ e arquivos estáticos em wwwroot/.
GuardiA.Agent (GuardiA.Agent/GuardiA.Agent.csproj)	Worker / serviço em execução no Windows para coleta e monitoramento.	Configurado como serviço/worker do host .NET (Microsoft.Extensions.Hosting / WindowsServices).
Visão geral do fluxo
GuardiA.Agent (Windows)  ──coleta/monitoramento──►  GuardiA.API  ◄──gestão──  GuardiA.Admin (Blazor)
                                                       │
                                                       ├── SQLite (guardia_vault.db)
                                                       ├── Storage/ (Clients, Credentials)
                                                       └── logs/ (Serilog)

GuardiA.Web  ── interface web principal / ponto de entrada
Estrutura do repositório

Além das pastas dos projetos, a raiz do repositório contém diretórios como:

Commands, Core, Endpoints, Espelho, Middleware, Migrations, Neveo, Properties, Services e wwwroot.

Atenção: antes de alterar ou remover pastas compartilhadas ou legadas, confira o estado do repositório com git status.

Pré-requisitos do ambiente
.NET SDK 10.0 (net10.0): verifique a instalação com:
powershell
dotnet --info
Git: para clonar, inspecionar histórico (git log, git status, git diff) e sincronizar com o repositório remoto.
Editor / IDE: Visual Studio Code (com extensões C# / .NET) ou Visual Studio compatível com .NET 10 e arquivos .slnx.
Windows / PowerShell (desenvolvimento local):
Política de execução habilitada para o usuário atual:
powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Módulo PSReadLine ativo no perfil ($PROFILE) para atalhos como busca no histórico (Ctrl+R) e colagem (Ctrl+V).
Windows é necessário para executar o GuardiA.Agent como serviço.
Como executar localmente

Abra o terminal na raiz do repositório (GuardiA).

1. Clonar o repositório
powershell
git clone <URL-DO-REPOSITORIO>
cd GuardiA
2. Restaurar e compilar a solução
powershell
dotnet restore GuardiA.slnx
dotnet build GuardiA.slnx --no-restore
3. Executar os projetos

Cada projeto pode ser executado individualmente, em terminais separados:

powershell
# Interface web principal (http://localhost:5000)
dotnet run --project GuardiA.Web/GuardiA.Web.csproj

# API
dotnet run --project GuardiA.API/GuardiA.API.csproj

# Painel administrativo (Blazor)
dotnet run --project GuardiA.Admin/GuardiA.Admin.csproj

# Agente / worker (Windows)
dotnet run --project GuardiA.Agent/GuardiA.Agent.csproj
4. Acessar
Serviço	Endereço local
Web	http://localhost:5000
API	Veja Properties/launchSettings.json do projeto
Admin	Veja Properties/launchSettings.json do projeto
Configuração
As configurações de cada projeto ficam nos respectivos appsettings.json e appsettings.Development.json.
Nunca versione segredos (chaves de API, senhas, tokens, credenciais de clientes). Use variáveis de ambiente ou User Secrets:
powershell
dotnet user-secrets init --project GuardiA.API/GuardiA.API.csproj
dotnet user-secrets set "NomeDaChave" "valor" --project GuardiA.API/GuardiA.API.csproj
Para alterar o ambiente de execução:
powershell
$env:ASPNETCORE_ENVIRONMENT = "Development"
Banco de dados e armazenamento
Banco: SQLite, arquivo guardia_vault.db (gerado pela GuardiA.API).
Migrations: ficam na pasta Migrations/.
Arquivos: a pasta Storage/ guarda dados em disco, como Storage/Clients e Storage/Credentials.

Segurança: guardia_vault.db e Storage/ contêm dados sensíveis. Mantenha-os fora do controle de versão (.gitignore) e restrinja o acesso no servidor.

Exemplo de entradas recomendadas no .gitignore:

gitignore
guardia_vault.db*
Storage/
logs/
bin/
obj/
Logs

A GuardiA.API usa Serilog e grava os logs na pasta logs/. Para acompanhar em tempo real no PowerShell:

powershell
Get-Content .\logs\<arquivo-de-log>.txt -Wait -Tail 50
Deploy no Render

A solução pode ser publicada como serviço web no Render.

Crie um Web Service no Render apontando para este repositório.
Configure o build e o start conforme o projeto a publicar (exemplo para a API):
Build Command:
bash
dotnet publish GuardiA.API/GuardiA.API.csproj -c Release -o out
Start Command:
bash
dotnet out/GuardiA.API.dll
Defina as variáveis de ambiente necessárias no painel do Render (segredos, ASPNETCORE_ENVIRONMENT=Production, porta etc.).
Se usar SQLite em produção, configure um disco persistente para guardia_vault.db e Storage/; sem isso, os dados são perdidos a cada novo deploy.

Ajuste os comandos conforme o Dockerfile ou o método de deploy que você estiver usando.

Fluxo de trabalho com Git
powershell
git status                 # ver alterações pendentes
git diff                   # ver o que mudou
git add .
git commit -m "feat: descrição objetiva da mudança"
git push origin main

Padrão de mensagens de commit sugerido: feat:, fix:, docs:, refactor:, chore:.

Solução de problemas
Problema	Possível causa / solução
dotnet não reconhecido	SDK não instalado ou fora do PATH. Reinstale o .NET SDK 10 e reabra o terminal.
Erro ao abrir GuardiA.slnx	IDE sem suporte a .slnx. Atualize o Visual Studio / VS Code e as extensões C#.
Script bloqueado no PowerShell	Execute Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser.
Porta em uso	Encerre o processo que usa a porta ou altere-a em launchSettings.json.
Banco SQLite bloqueado	Verifique se há mais de uma instância da API usando guardia_vault.db.
Agent não inicia como serviço	Execute o terminal como Administrador e confirme que está em Windows.
Contribuição
Faça um fork do repositório.
Crie uma branch: git checkout -b feat/minha-melhoria.
Faça os commits e envie: git push origin feat/minha-melhoria.
Abra um Pull Request descrevendo a mudança.
Autor

Allan Alves Menezes

GitHub: github.com/allan-alves-menezes
LinkedIn: linkedin.com/in/allan-alves-menezes-a2a082300