
# 6.2 Lista Navegação
Responsável: Igor Carvalho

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

## Dificuladades
- Entender como funciona o NavHost e como iria ocorrer a chamada de uma tela para outra
