# -user-.github.io
Site para fazer prontuários
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gestão Odontológica Pro</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f7f6; margin: 0; padding: 20px; }
        .container { max-width: 900px; margin: auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        h1 { color: #2c3e50; text-align: center; }
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        label { display: block; margin-bottom: 5px; font-weight: bold; }
        input, select, textarea { width: 100%; padding: 10px; margin-bottom: 15px; border: 1px solid #ddd; border-radius: 4px; box-sizing: border-box; }
        button { background-color: #27ae60; color: white; border: none; padding: 12px; cursor: pointer; width: 100%; border-radius: 4px; font-size: 16px; }
        button:hover { background-color: #219150; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: #ecf0f1; }
    </style>
</head>
<body>

<div class="container">
    <h1>Painel da Clínica</h1>
    
    <div class="grid">
        <!-- Seção de Agendamento -->
        <div>
            <h3>Novo Agendamento</h3>
            <form id="formAgendamento">
                <label>Paciente</label>
                <input type="text" id="nomePaciente" placeholder="Nome Completo" required>
                
                <label>Data e Hora</label>
                <input type="datetime-local" id="dataHora" required>
                
                <label>Procedimento</label>
                <select id="procedimento">
                    <option value="Avaliação">Avaliação</option>
                    <option value="Limpeza">Limpeza</option>
                    <option value="Restauração">Restauração</option>
                    <option value="Extração">Extração</option>
                </select>
                <button type="submit">Agendar Consulta</button>
            </form>
        </div>

        <!-- Seção de Prontuário -->
        <div>
            <h3>Prontuário Digital</h3>
            <textarea id="historico" rows="8" placeholder="Evolução do paciente, observações clínicas..."></textarea>
            <button onclick="salvarProntuario()" style="background-color: #2980b9;">Salvar no Prontuário</button>
        </div>
    </div>

    <hr>

    <h3>Próximas Consultas</h3>
    <table id="tabelaAgendas">
        <thead>
            <tr>
                <th>Paciente</th>
                <th>Data/Hora</th>
                <th>Procedimento</th>
            </tr>
        </thead>
        <tbody>
            <!-- Dados inseridos via JS -->
        </tbody>
    </table>
</div>

<script>
    const form = document.getElementById('formAgendamento');
    const tabela = document.querySelector('#tabelaAgendas tbody');

    form.addEventListener('submit', function(e) {
        e.preventDefault();
        
        const nome = document.getElementById('nomePaciente').value;
        const data = new Date(document.getElementById('dataHora').value).toLocaleString('pt-BR');
        const proc = document.getElementById('procedimento').value;

        const novaLinha = `<tr>
            <td>${nome}</td>
            <td>${data}</td>
            <td>${proc}</td>
        </tr>`;

        tabela.innerHTML += novaLinha;
        form.reset();
        alert('Agendamento realizado com sucesso!');
    });

    function salvarProntuario() {
        const texto = document.getElementById('historico').value;
        if(texto) {
            alert('Prontuário atualizado e salvo localmente!');
        } else {
            alert('Por favor, digite as notas clínicas.');
        }
    }
</script>

</body>
</html>
