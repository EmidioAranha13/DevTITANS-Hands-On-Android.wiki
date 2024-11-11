Responsável: Emídio Aranha 

# Objetivo

Definir o layout do conteúdo principal da página de login com estruturas composable
Definir uma preview

# Atividade 2.1

Foi criado um composable para a página login composta pelos seguintes componentes na estruturação:

 - Column 
   - Box (Faixa de cabeçalho do android)
     - Row 
       - Image
       - Text
   - Column
     - Text
     - Row
       - Text
       - OutlinedTextField
     - Row
       - Text
       - OutlinedTextField
     - Row
       - Checkbox
       - Text
     - Button

Segue abaixo screenshots da preview e da emulação:

![Login1](https://github.com/user-attachments/assets/dc4c9cd1-211f-4f85-814a-2106081fc769)
![login2](https://github.com/user-attachments/assets/f05b0606-23df-4c84-877f-eb007285112e)

# Atividade 2.2

Foi criado a seguinte classe para salvar os dados de login com as seguintes funções de controle

## Classe

`
package com.example.plaintext.ui.viewmodel

import android.util.Log
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.createSavedStateHandle
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory
import com.example.plaintext.data.dao.PasswordDao
import com.example.plaintext.data.model.Password
import com.example.plaintext.data.model.PasswordInfo
import com.example.plaintext.data.repository.LocalPasswordDBStore
import com.example.plaintext.data.repository.PasswordDBStore
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.launch
import javax.inject.Inject

data class LoginViewState(
    val checked: Boolean = false,
    val login: String = "",
    val password: String = "",
    val checkCredentials: (login: String, password: String) -> Boolean = { _, _ -> false },
    val navigateToSettings: () -> Unit = {},
    val navigateToList: (name: String) -> Unit = {},
)

@HiltViewModel
open class LoginViewModel @Inject constructor() : ViewModel() {
    var loginState by mutableStateOf(LoginViewState())
        private set

    fun onLoginChanged(login: String) {
        loginState = loginState.copy(login = login)
    }

    fun onPasswordChanged(password: String) {
        loginState = loginState.copy(password = password)
    }

    fun onCheckedChanged(checked: Boolean) {
        loginState = loginState.copy(checked = checked)
    }

    fun checkCredentials(login: String, password: String): Boolean {
        // To Debug login error
        //Log.d("PreferencesViewModel", "Checking credentials: input login=$login, input password=$password")
        //Log.d("PreferencesViewModel", "Stored credentials: login=${preferencesState.login}, password=${preferencesState.password}")
        return (
                loginState.login != "" && loginState.password != "" && login == loginState.login && password == loginState.password)
    }

    fun resetState() {
        loginState = LoginViewState()
    }
}
`





   
