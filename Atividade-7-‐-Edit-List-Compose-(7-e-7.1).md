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

# EditList Navegação
## AppState
O EditList é um objeto de tela (ou "screen") dentro de uma aplicação utilizando o Jetpack Compose e o sistema de navegação do Android. O EditList é uma das telas serializáveis definidas na sealed class Screen, onde cada tela representa um destino diferente na navegação do app. No caso do EditList, ele recebe um objeto PasswordInfo como parâmetro, representando as informações necessárias para editar uma senha.

Definição de EditList na sealed class Screen:

```
@Serializable
data class EditList(
    val password: PasswordInfo
);
```

EditList é um objeto serializável que armazena uma instância de PasswordInfo. A serialização (@Serializable) permite que esse objeto seja convertido para JSON, tornando-o adequado para ser passado através de navegação e, eventualmente, persistido, se necessário.
Função navigateToEditList no estado do app (JetcasterAppState):

```
fun navigateToEditList(password: PasswordInfo) {
    navController.navigate(Screen.EditList(password = password))
}
```
Essa função navega para a tela EditList. Ela utiliza o NavHostController (navController) para navegar para o destino EditList, incluindo password como parâmetro de navegação.
A navegação neste caso é dinâmica, pois é passada uma instância de PasswordInfo que, presumivelmente, contém detalhes que serão usados na tela EditList.

## NavHost
Tela EditList:
Esta rota define a navegação para a tela EditList, que recebe um objeto PasswordInfo como argumento.
typeMap é usado para mapear PasswordInfo para um tipo parcelável (parcelableType<PasswordInfo>()). Isso permite que o objeto PasswordInfo seja passado entre telas no Android, que exige serialização para garantir que os dados sejam transportáveis.
args é obtido usando toRoute<Screen.EditList>(), que converte o back stack entry em argumentos que EditList pode usar.
```
composable<Screen.EditList>(
    typeMap = mapOf(typeOf<PasswordInfo>() to parcelableType<PasswordInfo>())
) {
    val args = it.toRoute<Screen.EditList>()
    EditList(
        args,
        navigateBack = {},
        savePassword = { password -> Unit }
    )
}
```

EditList aceita três parâmetros: 
* args: que contém o objeto PasswordInfo para ser editado.
* navigateBack: função que deve permitir voltar à tela anterior (aqui está vazia e pode ser implementada conforme necessário).
* savePassword: função para salvar o PasswordInfo atualizado. No exemplo, é apenas uma função vazia ({ password -> Unit}), que pode ser configurada para salvar o estado da senha.

## List
Para chamar o Editlist para "Adicinar nova senha" é só chamar ele com campos vazios. Se quiser Chamar ele Para editar é só passar a passwordInfo.

```
fun ListView(
    listViewModel: ListViewModel,
    navigateToEdit: (password: PasswordInfo) -> Unit
) {
    Scaffold(
        topBar = { TopAppBar(title = { Text(stringResource(R.string.app_name)) }) },
        floatingActionButton = {
            AddButton(
                onClick = {
                    //Chamar o naviagteToEdit com campos do password vazios -> Add nova senha
                    navigateToEdit(PasswordInfo(id = 0, name = "", login = "", password = "", notes = ""))
                }
            )
        }
    ) { padding ->
        ListItemContent(
            modifier = Modifier.padding(padding),
            listState = listViewModel.listViewState
        ) { passwordInfo ->
            navigateToEdit(passwordInfo)
        }
    }
}
```
A Implementação da mudança do titulo é feita em:
```

    Scaffold (
        topBar = {
            TopBarComponent()
        },

        content = { padding ->
            Column (modifier = Modifier
                .fillMaxSize()
                .padding(padding)
            )
            {
                TitleScreen(
                    if (args.password.name.isEmpty() && args.password.login.isEmpty() &&
                    args.password.password.isEmpty() && args.password.notes.isEmpty()
                    ) {
                        "Adicionar nova senha"
                    } else {
                        "Editar Senha"
                    }
                )
```

Como resultado temos:<br>
![image](https://github.com/user-attachments/assets/b5a2a39d-0295-4691-8375-bb68711aeaa5)

Responsável por essas Atividades:
* Mateus Pantoja

