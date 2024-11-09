# Objetivos
A tela de login deve ler os estados atuais de login e senha e mostrar uma mensagem de erro caso seja inserido o login/senha errado.

# Responsáveis
Responsável 1: Lahis Almeida

```
- Criou uma função no ViewModel que verifica as credenciais no momento que o botão "Enviar" é apertado
- Exibiu um Toast com a mensagem "Login/Senha invalidos" caso as credenciais não estejam certas.
```

Responsável 2 : Emídio Aranha
```
Chamou a função de navegação para a tela "List" caso as credenciais estejam certas
Mergiou brach `auth` com as alterações anteriores (branch `master`)
```

# Etapas de Desenvolvimento da Atividade

## Criação de função no ViewModel que verifica as credenciais de login


## Exibição de feedback de crendenciais (Toast)

## Chamar a função de navegação para a tela "List" 

Ao final desta atividade, as alterações da branch ``auth`` foram sincronizadas com a branch ``master``

# Dificuldades Encontradas
* [Lahis] Tive bastante dificuldade em configurar em buildar o projeto no Android Studio no meu PC pessoal (Windows). Após ajustar as versões do gradle, finalmente consegui.
* [Lahis] No computador do laboratório, tive alguns problemas com o Android Studio:
  * Android Studio não pegava ctr+c/crtl+v. Resolvi isso reiniciando-o a IDE;
  * Emulador bloqueva os campos de login e senha. Resolvemos isso conectando um dispositivo real.