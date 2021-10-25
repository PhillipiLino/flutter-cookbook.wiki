# Instruções para Mac M1

Caso seu mac seja um M1, será necessário rodar o terminal no modo Rosetta para instalar as dependências, para isso siga as instruções abaixo:
1 - Abra a pasta Applications

2 - Duplique o aplicativo `Terminal.app`

3 - Na cópia pressione o botão direito e selecione a opção `Obter Informações`

4 - De um check na opção `Abrir com Rosetta`

5 - Feche a janela e reabra o terminal.

[Referência](https://osxdaily.com/2020/11/18/how-run-homebrew-x86-terminal-apple-silicon-mac/)

# Pré-requisitos

1 - Para android é necessário ter o [Android Studio](https://developer.android.com/studio?hl=pt&gclsrc=aw.ds&gclid=CjwKCAjw_L6LBhBbEiwA4c46uvqDhxp8JqXT7zyLKPFke35vuyA4EpquLfqkSXpO5kvnu4EGXyrQDxoC-VQQAvD_BwE) para o flutter ter acesso ao android SDK

2 - Para iOS é necessário ter o [XCode](https://apps.apple.com/br/app/xcode/id497799835?mt=12) instalado e o [Cocoapods](https://cocoapods.org/).

# Instalando Cocoapods

1 - Execute o comando abaixo para instalar o cocoapods:

`sudo gem install cocoapods`

# Instalando Dart
1 - Abra o terminal

2 - Execute o seguinte comando para instalar o Homebrew:

 `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

2 - Execute o seguinte comando para ter acesso ao repositório do dart:

`brew tap dart-lang/dart`

3 - Logo após, execute o comando abaixo para instalar:

`brew install dart`

# Instalando e configurando o Flutter

1 - Baixar o [Flutter](https://flutter.dev/docs/get-started/install)

2 - Extrair para a pasta desejada. Recomendo extrair na pasta do usuário, pois esta pasta extraída será sua base de instalação do Flutter:

`unzip ~/Downloads/flutter_macos_2.5.3-stable.zip -d ~/`

3 - Adicione o caminho do flutter às suas variáveis de ambiente para ser possível usar os comandos do flutter de qualquer lugar:

`export PATH="$PATH:/Users/<nome_do_usuario>/flutter/bin"`

4 - Rode o flutter doctor para verificar se possui alguma pendência da instalação:

`flutter doctor -v`

# Configurando o VSCode

1 - Baixe o [VSCode](https://code.visualstudio.com/Download)

2 - Depois de instalado, abra o VSCode

3 - Vá no menu View > Command Palette (ou cmd + shift+ P)

4 - No campo que aparece, digite `install extensions` e selecione a opção `Extensions: Install Extensions`

5 - Digite `flutter` na busca e instale o plugin do flutter

6 - Após a instalação feche e reabra o VSCode

