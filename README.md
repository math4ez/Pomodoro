# Pomodoro Timer

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

Temporizador Pomodoro para foco: alterna automaticamente entre períodos de trabalho e pausa, com durações configuráveis, barra de progresso, som e notificação ao trocar de fase.

## Demonstração

- **Demo ao vivo:** https://math4ez.github.io/Pomodoro/

![Tela principal do Pomodoro Timer](docs/screenshots/tela-principal.png)

![Timer rodando em período de trabalho](docs/screenshots/timer-rodando.png)

## O que o projeto faz

- Conta **25 minutos de trabalho** e **5 minutos de pausa** por padrão (técnica Pomodoro clássica).
- Permite ajustar as durações: trabalho de 1 a 60 min, pausa de 1 a 30 min.
- Botões **Iniciar**, **Pausar** e **Resetar**.
- Ao zerar, **alterna sozinho** entre trabalho e pausa e reinicia a contagem.
- Mostra o modo atual com indicador visual (**Trabalho** / **Pausa**).
- Exibe **barra de progresso** do período em andamento.
- Toca um som de alarme e mostra uma **notificação do navegador** ao trocar de fase (pede permissão na primeira abertura).

## Tecnologias

- **HTML5** e **CSS3** (layout responsivo, gradientes, variáveis CSS)
- **JavaScript** puro, sem build nem dependências
- Som de notificação hospedado no Mixkit e ícones de notificação do Flaticon (carregados de URLs externas)

## Como rodar localmente

Não precisa instalar nada — é só HTML, CSS e JS estático.

```bash
git clone https://github.com/math4ez/Pomodoro.git
cd Pomodoro
python3 -m http.server 8000
```

Depois abra http://localhost:8000 no navegador. Também funciona abrindo o `index.html` direto no navegador.

> O som e os ícones da notificação vêm de URLs externas, então é preciso estar online para ouvi-los/ver o ícone. O timer em si funciona offline.

## Estrutura de arquivos

```text
Pomodoro/
├── index.html   # Estrutura: indicador de modo, display, botões e configurações
├── script.js    # Lógica do timer, alternância trabalho/pausa, som e notificações
├── style.css    # Estilos, tema escuro e responsividade
└── LICENSE      # MIT
```

## Limitações e observações

- Não há persistência: ao fechar ou recarregar a página, as durações configuradas voltam para 25/5 min.
- A notificação do navegador só aparece se o usuário permitir; sem permissão, só o som avisa a troca de fase.
- O `index.html` tem estrutura HTML duplicada (dois `<!DOCTYPE html>`, resto de exportação do CodePen) e referencia um `styles.css` inexistente além do `style.css` correto; funciona no navegador, mas o arquivo precisa de limpeza.
- O `style.css` contém o mesmo bloco de regras duas vezes seguidas.
- Não há contagem de ciclos/pomodoros concluídos nem histórico de sessões.
- Projeto de estudo: sem testes automatizados.

## Licença

© 2026 Matheus Brasil. Todos os direitos reservados. Este código é disponibilizado apenas para visualização no portfólio; não é permitido copiar, usar, modificar ou redistribuir sem autorização prévia.
