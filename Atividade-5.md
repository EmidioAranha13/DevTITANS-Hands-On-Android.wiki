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
![image](https://github.com/user-attachments/assets/be69d830-8b05-4f87-9339-bdc5510ebd7a)
![image](https://github.com/user-attachments/assets/25c6ae2a-188d-408b-8491-77cb0fc53602)


## Dificuldades

 - Entender o funcionamento dos Composables e como chamar um Composable dentro do outro.
 - Dificuldades em escrever o código por pouco conhecimento da sintaxe da linguagem.

