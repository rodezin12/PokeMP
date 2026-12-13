# PokeMP

**Cliente multiplayer para Windows x64**  ·  Português (Brasil)  ·  Versão 1.0.0

[**Baixar o PokeMP para Windows x64**](https://github.com/rodezin12/PokeMP/releases/download/v1.0.0/PokeMP-1.0.0-Windows-x64.zip)  ·  [Todos os lançamentos](https://github.com/rodezin12/PokeMP/releases)  ·  [Relatar um problema](https://github.com/rodezin12/PokeMP/issues)

Jogue com outras pessoas no mesmo mundo. O cliente traz chat global, local e privado, registro de batalha, equipe arrastável, Pokédex, mochila, GTL e controles personalizáveis.

## Antes de baixar

- Tenha um PC com Windows x64 e uma cópia própria de Pokémon FireRed para GBA, edição dos EUA, código BPRE, revisão 1.0 ou 1.1.
- Peça ao anfitrião o link do diretório de servidores ou os dados de conexão à rede local. **Não há um mundo público pré-configurado.**
- O download contém apenas o cliente. O núcleo de emulação está incluído. Não é preciso instalar Python, Node.js ou outro emulador.

## Instalação

1. Baixe **PokeMP-1.0.0-Windows-x64.zip** no link acima. O botão verde **Code** baixa os arquivos deste repositório e não contém o aplicativo.
2. Clique com o botão direito no ZIP e escolha **Extrair Tudo**.
3. Abra a pasta **PokeMP** e execute **PokeMP.exe**. Mantenha os demais arquivos e pastas junto dele.

## Como entrar

| Tipo de conexão | O que fazer |
| --- | --- |
| Diretório de servidores | Cole o link HTTPS fornecido pelo anfitrião, clique em **Salvar** e selecione o mundo na lista. |
| Rede local | Informe o IPv4 do computador anfitrião e a porta indicada por ele, normalmente 8765. Para o primeiro acesso direto, obtenha o certificado público `mundo.crt` com o anfitrião e coloque-o junto ao executável. |
| Mesmo computador | Use **Este PC** apenas se houver um servidor compatível em execução nessa máquina. O endereço 127.0.0.1 sempre aponta para o seu próprio computador. |

Confira o endereço do mundo antes de se cadastrar. Use somente diretórios e servidores de confiança. Quem opera o servidor recebe os dados de cadastro e login. Se a identidade do servidor mudar, confirme a alteração com o anfitrião.

1. No primeiro acesso, escolha **Criar conta**. Informe usuário, e-mail, senha de pelo menos oito caracteres e nome do personagem. Use uma senha exclusiva. Se já tem conta, selecione **Entrar**.
2. Na biblioteca, clique em **+ Arquivo**, escolha seu arquivo `.gba` e selecione Kanto.
3. Combine o mesmo servidor com seus amigos para que vocês possam se encontrar.

## Atalhos

| Tecla | Ação | Tecla | Ação |
| --- | --- | --- | --- |
| Setas | Movimento | X / Z | Confirmar / Voltar |
| S | Mochila | N | Pokédex |
| C | Cartão do treinador | G | GTL |
| F2 | Chat | F6 | Equipe |
| O | Configurações | Alt + Enter | Tela cheia |

## Atualização e suporte

Feche o aplicativo e faça uma cópia da pasta de dados antes de atualizar. Em uma instalação nova, o caminho padrão é `%LOCALAPPDATA%\PokeMP\Jogadores\pokemp_data`. Extraia cada versão em uma pasta nova e utilize o mesmo mundo e a mesma conta.

Para relatar uma falha, informe a versão do cliente, o Windows usado e os passos para reproduzir o problema. Oculte dados pessoais nas capturas. Nunca publique senhas, tokens, chaves privadas, ROMs ou arquivos de progresso.

## Verificar o download

O executável desta versão não possui assinatura digital. O SHA-256 permite conferir se o ZIP baixado corresponde ao arquivo publicado. No PowerShell aberto na pasta do download, execute

```powershell
Get-FileHash .\PokeMP-1.0.0-Windows-x64.zip -Algorithm SHA256
```

O resultado esperado para a versão 1.0.0 é `c8a531f18ee153bdb2392e3089ed6c3a579d1ef24bfc113a84e1bfbcc7df8d85`.

---

PokeMP é um projeto independente, sem vínculo oficial com Nintendo, Game Freak ou The Pokémon Company. Este repositório distribui o cliente e a documentação para jogadores. Cada jogador fornece sua própria cópia do jogo.
