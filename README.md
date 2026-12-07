# Auth App — Autenticação e tarefas com Firebase

Aplicativo Flutter de estudo que implementa cadastro e login com e-mail e senha utilizando Firebase Authentication. Após a autenticação, o usuário pode acessar uma área privada e gerenciar suas próprias tarefas no Cloud Firestore.

## Objetivo

Praticar autenticação em aplicações mobile, gerenciamento de sessão, navegação conforme o estado de login e operações CRUD em dados associados ao usuário autenticado.

## Funcionalidades

### Autenticação
- Cadastro com e-mail, senha e confirmação de senha.
- Login com e-mail e senha.
- Validação local de campos obrigatórios e confirmação de senha.
- Tratamento de erros do Firebase Authentication.
- Monitoramento de sessão para decidir qual tela apresentar.
- Logout.

### Área autenticada e tarefas
- Exibição do e-mail da conta autenticada.
- Tela de acesso privado.
- Cadastro, listagem, edição e exclusão de tarefas.
- Atualização da lista em tempo real com snapshots do Firestore.
- Organização dos documentos por UID do usuário.

## Tecnologias

- Flutter e Dart
- Firebase Core
- Firebase Authentication
- Cloud Firestore
- Material Design 3

## Arquitetura e organização

```text
lib/
├── models/
│   └── tarefa.dart
├── screen/
│   ├── area_privada_screen.dart
│   ├── cadastro_screen.dart
│   ├── home_screen.dart
│   ├── login_screen.dart
│   ├── tarefa_form_screen.dart
│   └── tarefas_screen.dart
├── services/
│   ├── auth_service.dart
│   └── tarefa_service.dart
├── widgets/
│   ├── auth_gate.dart
│   └── auth_text_field.dart
├── firebase_options.dart
└── main.dart
```

- **AuthService:** centraliza cadastro, login, observação da sessão e logout.
- **AuthGate:** escuta `authStateChanges()` e apresenta a tela de login ou a área autenticada.
- **TarefaService:** concentra as operações no Firestore.
- **Tarefa:** representa os dados de uma tarefa.
- **Telas:** implementam os formulários, a área privada e a listagem de tarefas.

## Como funciona a autenticação

1. `main.dart` inicializa o Firebase antes de executar a interface.
2. `CadastroScreen` chama `createUserWithEmailAndPassword()` por meio de `AuthService`.
3. `LoginScreen` chama `signInWithEmailAndPassword()`.
4. `AuthGate` acompanha `authStateChanges()` para identificar se existe um usuário autenticado.
5. O Firebase SDK gerencia a sessão e os tokens de autenticação.
6. Ao sair, `signOut()` encerra a sessão e o fluxo retorna à tela de login.

O aplicativo não cria nem renova JWT manualmente. O Firebase Authentication gerencia as credenciais e os tokens do Firebase.

## Estrutura dos dados no Firestore

As tarefas são organizadas por usuário:

```text
users/
└── {uid}/
    └── tarefas/
        └── {tarefaId}
```

Cada documento de tarefa armazena título, descrição, situação de conclusão e data de criação. O UID é obtido do usuário autenticado pelo Firebase.

**Segurança:** a separação por UID no código não substitui as regras de segurança do Firestore. Configure e publique regras que permitam leitura e escrita somente quando `request.auth.uid == userId`. Não foi identificado um arquivo de regras versionado neste repositório.

## Requisitos

- Flutter SDK e Dart compatíveis com `pubspec.yaml`
- Android Studio ou VS Code
- Projeto Firebase configurado
- Firebase Authentication habilitado com o provedor E-mail/senha
- Cloud Firestore criado e configurado
- Configurações de plataforma geradas pelo FlutterFire

## Instalação e execução

```bash
git clone https://github.com/Moisasb/auth_app.git
cd auth_app
flutter pub get
flutter run
```

Se precisar configurar o Firebase em outra máquina, instale a FlutterFire CLI e gere novamente as configurações para o projeto Firebase:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Confira se o arquivo `lib/firebase_options.dart` corresponde ao projeto Firebase correto antes de executar.

## Dependências principais

```yaml
firebase_core: ^5.1.0
firebase_auth: ^7.0.1
cloud_firestore: ^7.2.0
```

As versões acima refletem as dependências declaradas no `pubspec.yaml` deste repositório; consulte o arquivo para a configuração atualizada.

## Pontos de atenção

- As regras do Firestore precisam ser configuradas no console ou versionadas em um arquivo próprio.
- O serviço de tarefas apresenta uma diferença na chave usada para a descrição entre cadastro e atualização (`descicao` e `descricao`). Recomenda-se padronizar o nome do campo antes de ampliar o uso do banco.
- Não armazene senhas ou tokens manualmente em arquivos locais. Utilize os mecanismos fornecidos pelo Firebase SDK.

## Aprendizados

Este projeto demonstra integração Flutter/Firebase, autenticação por e-mail e senha, gerenciamento de sessão, tratamento de exceções, organização em serviços e CRUD com atualização em tempo real no Firestore.

## Repositório

[github.com/Moisasb/auth_app](https://github.com/Moisasb/auth_app)
