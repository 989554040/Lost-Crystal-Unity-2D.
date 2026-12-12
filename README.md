# Lost Crystal – A Jornada Perdida
Projeto acadêmico de plataforma 2D. Um explorador recupera cristais para abrir portais em três ambientes: floresta, caverna e fortaleza.

## Executar
1. Instale Unity Hub e Unity 2022.3 LTS com suporte Windows Build.
2. Extraia o ZIP e adicione a pasta LostCrystal no Hub. Abra o projeto.
3. No menu Lost Crystal > Preparar cena, gere a cena principal. Se necessário, em Project Settings > Player, configure Active Input Handling como Input Manager (Old) ou Both.
4. Pressione Play e Enter. A/D ou setas: andar; Shift esquerdo: correr; Espaço: pular; W/S: escalar; Esc: pausa.
5. Colete oito cristais por fase e alcance o portal. Três vidas compartilhadas. Enter reinicia após vitória ou derrota.
6. File > Build Settings > Windows > Build. Compacte toda a pasta exportada, incluindo o .exe e a pasta Data.

## Estrutura
Assets/Scripts/LostCrystal.cs: geração de fases, física, controles, HUD, áudio e estados. Assets/Editor/Setup.cs: preparação da cena e configuração de build. Sprites e sons sintetizados por código, sem assets externos. Animações procedurais básicas; Animator e clipes dedicados ainda precisam ser implementados para cumprir integralmente a rubrica.

## Validação e publicação
Projeto não compilado neste ambiente. Teste todas as ações, transições, dano, pausa, vitória e derrota. Capture prints reais das três fases em Screenshots/. Publique o projeto no GitHub, excluindo Library, Temp, Logs e Builds. Não publique prints fictícios. 
