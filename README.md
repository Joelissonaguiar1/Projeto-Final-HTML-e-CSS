Nome do Projeto: "Dashboard de Clima e Hábitos Diários" (Weather & Habits Tracker)
Uma página única (Single Page Application visual) que combina a previsão do tempo fictícia ou real com um painel de monitoramento de hábitos diários, tarefas e foco.

🎯 Por que esse projeto é ótimo?
Prática de Layout: Usa muito CSS Grid e Flexbox para organizar os blocos (cards) de forma responsiva.

Estilização Criativa: Permite explorar efeitos modernos como Glassmorphism (efeito vidro fosco), sombras suaves, modo escuro (Dark Mode) e ícones minimalistas.

Componentes Reutilizáveis: Você vai criar vários blocos repetitivos (cards de hábitos, blocos de temperatura), o que treina muito bem a organização do seu CSS.

🧱 Estrutura da Página (O que vai ter no HTML):
Menu Lateral ou Barra Superior (Sidebar/Navbar):

Logo ou nome do app.

Links de navegação (Início, Hábitos, Configurações).

Botão de alternar entre Modo Claro / Modo Escuro.

Seção Principal (Dashboard Grid):

Card de Boas-Vindas / Clima: Exibe a cidade, temperatura atual (ex: 28°C), ícone de sol/chuva e uma frase motivacional do dia.

Card de Hábitos Diários (Checklist): Uma lista com caixas de seleção customizadas (checkboxes) para hábitos como: "Beber 2L de água", "Estudar 1h de programação", "Caminhada de 30 min".

Card de Tarefas Rápidas (To-Do): Espaço para adicionar e listar tarefas pendentes.

Card de Pomodoro / Foco: Um relógio estático simulando um timer de estudos com botões de "Iniciar" e "Pausar".

🎨 Desafios de CSS para praticar:
Variáveis CSS (:root): Crie uma paleta de cores para o modo claro e fácil de inverter para o modo escuro alterando apenas algumas variáveis.

Glassmorphism: Use background: rgba(255, 255, 255, 0.1); com backdrop-filter: blur(10px); para dar um visual moderno de vidro sobre um fundo gradiente colorido.

Responsividade (@media queries): Garanta que no celular os cards fiquem empilhados um abaixo do outro, e no computador fiquem lado a lado em formato de grade.

Transições suaves: Adicione transition: all 0.3s ease; nos botões e cards para quando o mouse passar por cima (:hover).
