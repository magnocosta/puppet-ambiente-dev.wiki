####DEV_RAILS
Essa máquina vem com os itens abaixo configurados e prontos para serem utilizados:
  
* MongoDB;
* Redis;
* Git
* Vim;
* Curl;
* RVM;
* Versão do Ruby "ruby-2.1.2";
* Usuário "admin" para o gerenciamento do sistema;
  
Na pasta *'Root'* acesse a máquina via ssh com o comando abaixo:
<pre>
$ vagrant ssh
</pre>
  
Altere a senha do usuário admin com o comando abaixo:
<pre>
$ sudo passwd admin
</pre>

Utilize esse usuário para trabalhar na máquina com o comando abaixo:
<pre>
$ su admin
//Digite sua senha e depois
$ bash --login
</pre>
  
Pronto sua máquina esta pronta para o desenvolvimento, a pasta onde seu projeto será sincronizado entre seu PC e a máquina virtual é *'/var/ruby_apps'*, sendo assim tudo que for colocado na pasta apps citada anteriormente será sincronizada automaticamente pelo Vagrant na pasta *'ruby_apps'*.
  
**Dica:** Caso algum passo acima falhe destrua sua maquina virtual e comece tudo novamente.