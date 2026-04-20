# Formul-rio-de-Pesquisa-no-FreeCodeCamp
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Pesquisa sobre TSI </title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e1e2f, #2a5298);
      color: #ffffff;
      margin: 0;
      padding: 20px;
    }

    .container {
      max-width: 750px;
      margin: auto;
      background: rgba(0, 0, 0, 0.7);
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 0 15px rgba(0,0,0,0.5);
    }

    h1 {
      text-align: center;
      color: #00d4ff;
    }

    p {
      text-align: center;
      margin-bottom: 20px;
    }

    label {
      display: block;
      margin-top: 15px;
      font-weight: bold;
    }

    input, select, textarea, button {
      width: 100%;
      padding: 10px;
      margin-top: 5px;
      border-radius: 6px;
      border: none;
      font-size: 14px;
    }

    textarea {
      resize: vertical;
    }

    .inline {
      width: auto;
      margin-right: 10px;
    }

    .grupo {
      margin-top: 10px;
    }

    button {
      margin-top: 20px;
      background: #00d4ff;
      color: #000;
      font-weight: bold;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #00aacc;
    }
  </style>
</head>

<body>

  <div class="container">

    <h1 id="title">Pesquisa sobre TSI</h1>

    <p id="description">
      Este formulario temo objetivo de entender o perfil dos estudantes do curso de Sistemas para Internet.
    </p>

    <form id="survey-form">

      <!-- Nome -->
      <label id="name-label" for="name">Nome completo</label>
      <input 
        type="text" 
        id="name" 
        placeholder="Digite seu nome completo"
        required
      >

      <!-- Email -->
      <label id="email-label" for="email">E-mail</label>
      <input 
        type="email" 
        id="email" 
        placeholder="Digite seu e-mail"
        required
      >

      <!-- Idade -->
      <label id="number-label" for="number">Idade</label>
      <input 
        type="number" 
        id="number" 
        min="14" 
        max="100" 
        placeholder="Ex: 18"
      >

      <!-- Dropdown -->
      <label for="dropdown">Qual seu nível de experiência em tecnologia?</label>
      <select id="dropdown">
        <option value="">Selecione uma opção</option>
        <option value="iniciante">Iniciante</option>
        <option value="intermediario">Intermediario</option>
        <option value="avancado">Avançado</option>
      </select>

      <!-- Radio -->
      <label>Por que escolheu Sistemas para Internet?</label>
      <div class="grupo">
        <input type="radio" name="motivo" value="carreira" class="inline"> Carreira<br>
        <input type="radio" name="motivo" value="interesse" class="inline"> Interesse pessoal<br>
        <input type="radio" name="motivo" value="dinheiro" class="inline"> Financeiro<br>
      </div>

      <!-- Checkbox -->
      <label>Quais áreas você mais quer aprender?</label>
      <div class="grupo">
        <input type="checkbox" value="frontend" class="inline"> Front-end<br>
        <input type="checkbox" value="backend" class="inline"> Back-end<br>
        <input type="checkbox" value="banco" class="inline"> Sistemas para Internet<br>
        <input type="checkbox" value="ux" class="inline"> UI/UX<br>
      </div>

      <!-- Comentário -->
      <label for="comentario">Quais são seus objetivos com o curso?</label>
      <textarea 
        id="comentario" 
        placeholder="Ex: criar seus projetos próprios"
      ></textarea>

      <!-- Submit -->
      <button id="submit" type="submit">Enviar</button>

    </form>

  </div>

</body>
</html>
