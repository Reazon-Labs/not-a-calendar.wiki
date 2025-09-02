```mermaid
flowchart BT

shortcuts(ShortcutManager)
cmdmng(CommandsManager)
cmd(Command)
helloworldcmd(HelloWorldCommand)

helloworldcmd --> cmd
cmd --o cmdmng
cmdmng -->|Singleton| shortcuts
```