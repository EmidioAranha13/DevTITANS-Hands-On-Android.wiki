Responsável: Igor Carvalho

## Atividades

Foram realizadas as seguintes alterções no arquivo `List.kt`:

- Modificação da função composable ListView para estruturação da tela utilizando o Scaffold
- Chamada da função composable ListItemContent para criação lista utilizando a LazyColumn
- Adicionar add FAB na estrutura do Scaffold
- Usar a função ListItemContent para exibir os items da lista

Resultado:

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ListView(
    listViewModel: ListViewModel,
    navigateToEdit: (password: PasswordInfo) -> Unit
) {
    Scaffold(
        topBar = { TopAppBar(title = { Text(stringResource(R.string.app_name)) }) },
        floatingActionButton = { AddButton( onClick = {}) }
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
## Dificuldades

 - Entender o funcionamento dos Composables e como chamar um Composable dentro do outro.
 - Dificuldades em escrever o código por pouco conhecimento da sintaxe da linguagem.

