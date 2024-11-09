Responsável: Mateus Pantoja
# Editlist Compose

Obtenção do Contexto com LocalContext.current:

`val context = LocalContext.current`

Aqui, LocalContext.current é usado para obter o contexto da atividade ou aplicação. Esse contexto é necessário para exibir um Toast posteriormente, pois ele depende do contexto para saber onde exibir a notificação.

Criação do Estado EditListState:

```
val editListState = EditListState (
    nomeState = rememberSaveable { mutableStateOf(args.password.name) },
    usuarioState = rememberSaveable { mutableStateOf(args.password.login) },
    senhaState = rememberSaveable { mutableStateOf(args.password.password) },
    notasState = rememberSaveable { mutableStateOf(args.password.notes) },
)
```


Aqui, EditListState armazena o estado dos campos de entrada (nome, usuário, senha e notas). Cada campo é inicializado com o valor correspondente do objeto args.password. rememberSaveable é usado para salvar o estado mesmo que a interface Compose seja recriada, e mutableStateOf faz com que esses valores possam ser modificados reativamente.

Estrutura Scaffold:
```
Scaffold (
    topBar = {
        TopBarComponent()
    },
    content = { padding ->
        ...
    }
)
```

O Scaffold fornece uma estrutura básica para a interface, com áreas definidas para o topBar e o content. TopBarComponent() é um composable que exibe a barra superior da interface. O content define o conteúdo principal da tela.

Conteúdo da Tela com Column:

```
Column (modifier = Modifier
    .fillMaxSize()
    .padding(padding)
) {
    ...
}
```

Dentro do Scaffold, uma Column é usada para organizar o layout da tela verticalmente. fillMaxSize ocupa todo o espaço disponível, e padding(padding) aplica o preenchimento definido pelo Scaffold.

Exibição de Campos de Entrada e Título:
```
TitleScreen("Adicionar nova Senha")
EditInput("Nome", editListState.nomeState)
EditInput("Usuario", editListState.usuarioState)
EditInput("Senha", editListState.senhaState)
EditInput("Notas", editListState.notasState, textInputHeight = 240)
```

TitleScreen exibe um título, e EditInput é usado para criar campos de entrada para o nome, usuário, senha e notas. Cada EditInput recebe um rótulo e o estado correspondente (nomeState, usuarioState, etc.) de editListState.

Botão "Salvar" com Verificação de Campos:<br>
```
Button(
    onClick = {
        val updatedPassword = PasswordInfo(
            id = args.password.id,
            name = editListState.nomeState.value,
            login = editListState.usuarioState.value,
            password = editListState.senhaState.value,
            notes = editListState.notasState.value
        )

        if (!isPasswordEmpty(updatedPassword)) {
            savePassword(updatedPassword)
        } else {
            Toast.makeText(
                context,
                "Todos os campos estão vazios. Nada foi salvo.",
                Toast.LENGTH_SHORT
            ).show()
        }
    },
) {
    Text("Salvar")
}
```
Aqui, um Button é criado para salvar as informações inseridas. Quando o botão é pressionado, um novo PasswordInfo é criado com os valores atualizados dos campos de entrada.

A função isPasswordEmpty verifica se todos os campos estão vazios. Se não estiverem vazios, a função savePassword é chamada, passando o novo PasswordInfo.
Se todos os campos estiverem vazios, um Toast é exibido usando Toast.makeText e o contexto obtido anteriormente. A mensagem "Todos os campos estão vazios. Nada foi salvo." é exibida ao usuário.

Aqui o resultado:<br>
![image](https://github.com/user-attachments/assets/23c78014-4623-497b-a25b-5f8934d3cc62)






