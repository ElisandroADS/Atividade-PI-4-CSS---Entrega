# Atividade-PI-4-CSS---Entrega

## HTML 

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Exercício de CSS</title>
    <link rel="stylesheet" href="styles.css" />
  </head>

  <!-- NÃO ALTERE ESTE ARQUIVO, SOMENTE O ARQUIVO style.css -->

  <body>
    <div class="container">
      <div class="cabecalho">
        <div class="titulo"><b><p>Título Principal</p></b></div>
        <div class= "subtitulo"><p>Este é o subtítulo que precisa de estilo específico.</p></div>
      </div>

      <div class="conteudo">
        <h1>Titulo do paragrafo</h1>
        <p>Este é o parágrafo que herdará estilos aplicados em div pai.</p>
        <p>Filhop1</p>
        <p style="color: purple;"><sub>Filhop2</sub></p>
        <p>Filhop3</p>

      </div>
    </div>
  </body>
</html>


## CSS

/* Siga as orientações no arquivo README para concluir o exercício */

.container {
    font-family: Arial, sans-serif;
    padding: 20px;
    background-color: green;
}

.cabecalho
{
    background-color: #eb4034;
    text-align: center;
}

.titulo
{
     color: white ;
     font-size: 32px;
}

.subtitulo
{
    color: black;
}

.conteudo
{
    background-color: yellow;
    color: black;
    
}
.conteudo,p
{
    color: #E4005A;
    font-size: 42px;
}

