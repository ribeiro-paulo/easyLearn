<p align="center">
  <img src="docs/images/icone.webp" alt="Ícone do EasyLearning" width="120">
</p>

<h1 align="center">EasyLearning</h1>

<p align="center">
  <strong>Estudar nunca foi tão fácil.</strong><br>
  Aplicativo Android para ministrar, vender e assistir aulas online.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/linguagem-Kotlin%20%2F%20Java-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin e Java">
  <img src="https://img.shields.io/badge/backend-Firebase-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/vers%C3%A3o-1.0-F4511E" alt="Versão 1.0">
</p>

## Sumário

- [Sobre](#sobre)
- [Telas](#telas)
- [Funcionalidades](#funcionalidades)
- [Como funciona](#como-funciona)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Desenvolvedores](#desenvolvedores)

## Sobre

O **EasyLearning** é um aplicativo de ensino a distância que conecta alunos e professores por meio de cursos, videoaulas e materiais de apoio. A plataforma permite explorar conteúdos, realizar matrículas, avaliar aulas e acessar materiais de apoio, tornando o aprendizado mais acessível e flexível.

Além de assistir, o professor pode criar o próprio canal, publicar cursos e enviar vídeos, e o aluno pode comprar cursos pagos ou se inscrever nos gratuitos.

## Telas

<table>
  <tr>
    <td align="center"><img src="docs/images/onboarding.webp" alt="Tela de introdução" width="220"><br><sub>Introdução</sub></td>
    <td align="center"><img src="docs/images/destaques.webp" alt="Tela de destaques" width="220"><br><sub>Destaques e busca</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/curso.png" alt="Página do curso" width="220"><br><sub>Página do curso e módulos</sub></td>
    <td align="center"><img src="docs/images/aula.png" alt="Tela da aula" width="220"><br><sub>Player de aula</sub></td>
  </tr>
</table>

## Funcionalidades

| Recurso | Descrição |
|---|---|
| **Destaques** | Página inicial com busca, canais em alta, principais cursos e recomendações. |
| **Cursos gratuitos e pagos** | Cada curso indica se é gratuito ou tem preço. Os pagos passam pela tela de pagamento. |
| **Matrícula** | Inscrição em cursos com um toque, direto na página do curso. |
| **Módulos e aulas** | Conteúdo organizado em módulos, com a lista de aulas de cada um. |
| **Player de vídeo** | Reprodução de aulas com controles de avanço, tela cheia e progresso. |
| **Avaliação** | Botões "Gostei" e "Não gostei" em cada aula. |
| **Material de apoio** | Acesso ao material complementar de cada aula. |
| **Meus cursos e disciplinas** | Acompanhamento dos cursos em andamento e organização por disciplina. |
| **Mensagens e notificações** | Caixa de mensagens e tela de notificações. |
| **Canal do professor** | Criação e edição de cursos e vídeos, além da gestão do próprio canal. |
| **Conta** | Cadastro, login com e-mail ou Google, recuperação de senha e edição de perfil. |

## Como funciona

```mermaid
flowchart LR
    A[Aluno abre o app] --> B{Login ou cadastro}
    B --> C[Destaques]
    C --> D[Escolhe um curso]
    D --> E{Curso é pago?}
    E -->|Sim| F[Pagamento]
    E -->|Não| G[Inscrição gratuita]
    F --> G
    G --> H[Meus cursos]
    H --> I[Assiste às aulas e avalia]
```

1. O usuário cria uma conta ou entra com e-mail ou Google.
2. Na tela de destaques, busca ou navega por canais e cursos.
3. Na página do curso, vê os módulos e faz a inscrição (com pagamento, se for pago).
4. As aulas ficam em **Meus cursos**, onde o aluno assiste, avalia e acessa o material de apoio.

## Tecnologias

- **Kotlin** e **Java** com Android SDK
- **Firebase** (Authentication, Realtime Database e Storage)
- **Google Sign-In** (Play Services Auth)
- **Glide** para imagens e **Jiecao Video Player** para as aulas
- **Navigation Component**, **Material Components** e **RxJava**

## Como executar

Pré-requisitos: Android Studio e um projeto no [Firebase Console](https://console.firebase.google.com/) com o app Android cadastrado (pacote `com.gmmp.easylearn`).

```bash
git clone https://github.com/ribeiro-paulo/easyLearn.git
cd easyLearn
```

1. Baixe o `google-services.json` do seu projeto Firebase e coloque em `app/`.
2. Ative os métodos de login **E-mail/senha** e **Google** no Firebase Authentication. Para o login com Google, adicione a impressão digital SHA-1 do seu certificado.
3. Abra a pasta no Android Studio e aguarde a sincronização do Gradle.
4. Execute em um dispositivo ou emulador com Android 4.2 (API 17) ou superior.

## Estrutura do projeto

```
app/src/main/java/com/gmmp/easylearn/
├── activity/   # Login, cadastro, curso, aula, pagamento, canal, notificações
├── fragment/   # Destaques, meus cursos, disciplinas, mensagens e conta
├── adapter/    # Listas de cursos, canais, aulas e mensagens
├── model/      # Curso, Aula, Módulo, Usuário, Vídeo, Mensagem e outros
└── helper/     # Utilitários e componentes de apoio
```

## Desenvolvedores

* Gladson Souza de Araújo
* Maria Regina Araújo Souza
* Mirlândio Silva de Souza Júnior
* Paulo Victor Ribeiro da Silva

**Orientador:** Emmerson Santa Rita
