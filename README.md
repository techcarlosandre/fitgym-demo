# 🚀 Fit Gin
Ecossistema completo de saúde e fitness composto por aplicação Web para administradores, API RESTful robusta e aplicativo Mobile para alunos controlarem seus treinos e evolução.

---

## 📷 Demonstração Visual e Acesso
> **Nota:** O código-fonte deste projeto é proprietário e mantido de forma privada. Esta página serve como vitrine técnica, demonstração de arquitetura e usabilidade.

*   🌐 **Acesse a aplicação rodando:** [Clique aqui para acessar o Deploy Ativo](https://projetos.techcarlos.com.br/fitgym)
*   🎥 **Vídeo de Demonstração (Walkthrough):** [Assista ao funcionamento na prática](https://github.com/techcarlosandre/portfolio-carlos/raw/main/public/fitgym/fitgym-app_opt.mp4)

---

## ✨ Funcionalidades Principais
*   🏋️ **Treinos e Fichas Modulares (Mobile)** — Alunos acessam suas fichas de exercícios de forma dinâmica com cronômetros de descanso integrados.
*   📈 **Dashboard de Evolução Física (Web)** — Acompanhamento detalhado de peso, medidas e percentual de gordura do aluno em formato de gráfico.
*   🔒 **Gestão de Planos e Matrículas** — Controle financeiro automatizado, recorrência de cobranças e notificações de vencimento de planos.

## 🛠️ Stack Tecnológica & Arquitetura
*   **Frontend (Admin Web):** React 18, Vite, Framer Motion, TailwindCSS, Lucide Icons.
*   **Backend & APIs:** Java 17 + Spring Boot, Spring Security (JWT), Hibernate/JPA.
*   **Mobile (App Aluno):** Flutter (Dart) com gerenciamento de estado reativo.
*   **Banco de Dados & Persistência:** PostgreSQL (gerenciado via migrations estruturadas).

## 🏗️ Diferenciais Técnicos Aplicados
*   **Backend Multicamadas de Alta Escala:** Arquitetura limpa utilizando Padrões de Projeto (Design Patterns) como DTOs, Controllers, Services e Repositories no Spring Boot.
*   **Mobile Nativo Liso:** Aplicativo construído em Flutter rodando a 60 FPS estáveis, com cache local SQLite para funcionamento offline na academia.
*   **Autenticação JWT Robusta:** Segurança baseada em tokens JWT expiráveis controlados pelo Spring Security no gateway da API.
