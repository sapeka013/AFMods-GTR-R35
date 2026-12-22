# AFMods-GTR-R35

AFMods: Nissan GT-R R35 Nismo e AF Velocimeter para GTA 6

<p align="center">
  <img src="./banner.png" alt="AFMods: GT-R R35 Nismo no lugar do Elegy de 1990, para GTA 6 no PC" width="100%">
</p>

<p align="center">
  O Nissan GT-R R35 Nismo no lugar do Elegy de 1990, por fora e por dentro.<br>
  Agora com o <b>AF Velocimeter</b>, um velocímetro opcional para qualquer carro.<br>
  Funciona no <b>Vodka 0.9.0</b> e no <b>LarpMoreBetter 0.8.1</b>.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="./baixar.png" alt="Baixar o instalador" width="300"></a>
</p>

- **Carro completo:** carroceria, cabine e painel do R35, de perto e de longe.
- **Luzes do R35:** faróis, setas, lanternas em anel e luz da placa.
- **Aerofólios da oficina** ajustados ao porta-malas.
- **Velocímetro opcional:** nove modelos na tela, com menu para personalizar.
- **Um instalador para os dois:** instale e remova o carro e o velocímetro juntos ou separados.

## <img src="./t-instalar.png" alt="Como instalar" height="42">

1. Abra o seu launcher uma vez, escolha a pasta do jogo e depois feche tudo.
2. [Baixe o instalador](../../releases/latest) e abra o arquivo.
3. Na aba **GT-R R35 Nismo**, escolha **Vodka** ou **LarpMoreBetter**.
4. Se quiser o velocímetro também, marque **Instalar também o AF Velocimeter**.
5. Clique em **Instalar**. Quando aparecer a mensagem verde, abra o launcher normalmente e jogue.

<p align="center">
  <img src="./instalador.png" alt="Janela do instalador na aba GT-R R35 Nismo, com a opção de instalar também o velocímetro" width="720">
</p>

**Quer só o velocímetro?** Abra a aba **AF Velocimeter** e clique em **Instalar**.

<p align="center">
  <img src="./instalador-velocimetro.png" alt="Janela do instalador na aba AF Velocimeter" width="720">
</p>

Para remover, abra o instalador, escolha a aba do mod e clique em **Desinstalar**. Ao remover o R35, o Elegy original volta.

## <img src="./t-velocimetro.png" alt="O velocímetro" height="42">

O AF Velocimeter mostra na tela a velocidade em km/h, a marcha, o combustível e o nitro. Funciona em qualquer carro, não só no R35.

<p align="center">
  <img src="./velocimetros.png" alt="Os nove modelos: Original, Racing, Digital, Classic, Supercar, Neon, Drift, Rally e Future" width="100%">
</p>

Entre em um carro e aperte **F8** para abrir o menu.

| Tecla | O que faz |
| --- | --- |
| F8 | Abre e fecha o menu |
| Setas para cima e para baixo | Escolhem a opção |
| Setas para os lados | Mudam o valor |
| Enter | Seleciona |
| Backspace | Fecha o menu |

No menu você liga ou desliga o velocímetro e muda o modelo, o tamanho, a opacidade e a posição na tela.

**Antes de usar, saiba que:**

- O **F8** também muda a câmera automática do carro, porque o Vodka e o LarpMoreBetter já usam essa tecla.
- A marcha e a carga do nitro são estimativas, calculadas pelo comportamento do carro.
- O velocímetro usa o **VISE**, que já vem no instalador. Não precisa baixar nada separado.

## <img src="./t-precisa.png" alt="O que você precisa" height="42">

| Item | Versão |
| --- | --- |
| Windows | 10 ou 11, de 64 bits |
| Launcher | Vodka 0.9.0 ou LarpMoreBetter 0.8.1 |
| Espaço livre | 700 MB |

O mod não traz nenhum arquivo do jogo.

## <img src="./t-duvidas.png" alt="Se algo der errado" height="42">

<details>
<summary><b>O Windows mostrou um aviso azul</b></summary>
<br>

O programa não tem assinatura digital, por isso o Windows avisa. Clique em **Mais informações** e depois em **Executar assim mesmo**. Para conferir se o arquivo é o original, compare o código SHA-256:

`COLE-AQUI-O-CODIGO-DO-ARQUIVO-NOVO`

</details>

<details>
<summary><b>O carro não apareceu</b></summary>
<br>

Confira se os mods estão ligados no launcher. No LarpMoreBetter, deixe a opção **Clean Session** desligada. O arquivo `GTR-R35/registro.txt`, na pasta do launcher, mostra se o carro foi carregado.

</details>

<details>
<summary><b>O velocímetro não apareceu</b></summary>
<br>

1. Entre em um carro e aperte **F8**. Veja se a opção **Velocimetro** está em **ON**. 
2. Se nada abrir, instale de novo pela aba **AF Velocimeter**.

O arquivo `vise.log` mostra o que aconteceu. Ele fica ao lado do `vodka.exe` ou, no LarpMoreBetter, na pasta `bin`.

</details>

<details>
<summary><b>O mouse ou o teclado parou de responder</b></summary>
<br>

A tecla **Insert** ativa uma tela invisível do VISE. Aperte **Insert** de novo para voltar ao normal.

</details>

<details>
<summary><b>Já uso o VISE com outros mods</b></summary>
<br>

Se o seu VISE for a versão 0.9.7 ou mais nova, o instalador mantém o seu. Se for mais antigo, ele atualiza. Ao desinstalar, o VISE fica se outro mod estiver usando.

</details>

<details>
<summary><b>Atualizei o launcher e o mod sumiu</b></summary>
<br>

Abra o instalador e clique em **Instalar** de novo. Se não funcionar, espere uma versão do mod feita para o launcher novo.

</details>

## <img src="./t-creditos.png" alt="Créditos e termos de uso" height="42">

**AFMods**

- **Criação e desenvolvimento:** AFMods (iuryaf).
- **GT-R R35:** adaptação para o jogo, scripts e instalador por AFMods.
- **AF Velocimeter:** script, modelos e menu por AFMods.

**Projetos de terceiros incluídos no instalador**

| Projeto | Autor | Licença |
| --- | --- | --- |
| [VISE 0.9.7](https://github.com/letilav0/VISE) | letilav0 | MIT |
| [ViceHook](https://github.com/0x000NULL/vicehook), pesquisa usada pelo VISE | Ethan Aldrich | MIT |
| [Luau](https://github.com/luau-lang/luau), linguagem usada pelo VISE | Roblox Corporation e Lua.org, PUC-Rio | MIT |

Os textos completos dessas licenças são instalados na pasta `licenses`, junto com o VISE. Obrigado a todos os autores.

**Termos de uso**

© 2026 AFMods. Todos os direitos reservados sobre o conteúdo criado pela AFMods. Os projetos de terceiros seguem as licenças dos seus autores, e as regras abaixo não valem para eles.

**É proibido:**
- Redistribuir ou republicar o mod sem autorização.
- Comercializar o mod.
- Modificar e redistribuir o projeto sem autorização.
- Remover os créditos ou reivindicar sua autoria.

Compartilhe exclusivamente o link oficial deste repositório.

Projeto independente de fãs, sem vínculo oficial com a Rockstar Games, a Nissan, o VISE ou os projetos Vodka e LarpMoreBetter.
