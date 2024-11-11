# 6.2 Lista Navegação
### Responsável Pela lista (Atividades 5 & 6.2) : Igor Carvalho
### Responsável pelo Banco de dados (Atividades 6 & 6.1): Thiago Wesley

## Atividades

- Foram adicionadas as entradas correspondentes para a tela List no NavHost.
- Foi adicionada a função de navegação para o destino List (AppState).

Resultados:

`PlainTextApp.kt`
```kotlin
composable<Screen.List> {
    List_screen(
        listViewModel = ListViewModel(),
        navigateToEdit = { passwordInfo ->
                    
        }
    )
}
```

`PlainTextAppState.kt`
```kotlin
fun navigateToList() {
    navController.navigate(Screen.List)
}
```

`List.kt`
```kotlin
@Composable
fun List_screen(
    listViewModel: ListViewModel,
    navigateToEdit: (password: PasswordInfo) -> Unit
) {
    ListView(listViewModel, navigateToEdit)
}
```

![Peek 2024-11-09 15-20](https://github.com/user-attachments/assets/5c720245-6605-4020-b73d-689741d28247)

## Dificuladades
- Entender como funciona o NavHost e como iria ocorrer a chamada de uma tela para outra
