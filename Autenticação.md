# Table of Contents

1. [Notes](#notes)
2. [Pages](#pages)


## Notes

Todo o conteúdo da aplicação é restrito às pessoas autenticadas

Além disso, após o processo de autenticação, os conteúdos são liberados dinamicamente, de acordo com os níveis de acesso da pessoa autenticada. Portanto, pessoas com privilégios distintos possuem permissões igualmente distintas.

⬆️ [Voltar](#table-of-contents)

## Pages

### Login

Esta é a página inicial da aplicação, bem como a página padrão de redirecionamento na hipótese de tentativa de acesso a conteúdo restrito sem se estar autenticado.

O processo de autenticação é disparado a partir desta página com os seguintes campos:

* Usuário (obrigatório): Usuário de rede
* Senha (obrigatório): Senha de rede

Se as informações solicitadas nos respectivos campos estiverem corretas, o acesso ao conteúdo restrito será liberado clicando-se no botão **Login**. A navegação será redirecionada para a ***URL*** que se tentou acessar previamente ou, se não for o caso, para a [Página Home](home)

      <p class="py-2">Sempre que se tentar acessar esta página já estando autenticado, a navegação será redirecionada igualmente para a <a class="link" href="{{ route('restrito.home') }}">Página <span class="italic">{{ __('strings.home') }}</span></a>.</p>

      <p class="py-2">Por fim, caso as credenciais expirem por algum motivo após a autenticação, a navegação será redirecionada para esta página na primeira tentativa de acesso a algum conteúdo restrito.</p>

⬆️ [Voltar](#table-of-contents)