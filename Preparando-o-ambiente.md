# Instruções para Mac M1

Caso seu mac seja um M1, será necessário rodar o terminal no modo Rosetta para instalar as dependências, para isso siga as instruções abaixo:
- Abra a pasta Applications
- Duplique o aplicativo Terminal.app
- Na cópia pressione o botão direito e selecione a opção `Obter Informações`
- De um check na opção `Abrir com Rosetta`
- Feche a janela e reabra o terminal.

[Referência](https://osxdaily.com/2020/11/18/how-run-homebrew-x86-terminal-apple-silicon-mac/)

# Instalando Dart
1 - Instale o Homebrew executando o seguinte comando:

 `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

2 - Execute o seguinte comando para ter acesso ao repositório do dart:

`brew tap dart-lang/dart`

3 - Logo após, execute o comando abaixo para instalar:

`brew install dart`


