# Instagram Evil portal (ESP32)- 
Script feito de um Brasileiro para brasileiros

# Como ele funciona ?
1. Após ligar a ESP32, ela vai gerar um ponto de acesso (Acess Point) que roda em um servidor local (localhost)
2. Basta esperar a vitima se conectar a rede que nomeei como "FREE_WIFI" que ela irá ser redirecionada para um site simples em HTML e CSS que copia a interface de login do instagram
3. Assim que ela por as credenciais (email ou telefone e senha ) vai aparecer uma falsa mensagem para ela dizendo q está conectando na rede, mas as informções dela já estarão nas paginas de admin e creds
4. Você como atacante vai conectar na mesma rede e por no seu navegador o seguinte site 172.0.0.1/admin (localhost), nesse painel você irá ter acesso as credenciais capturadas, podendo limpar-las ou atualizar-las
5. Caso você só queira ver as credenciais, conecte-se a rede e ponha no seu navegador o seguinte site: 172.0.0.1/creds (localhost)


# O que contem ?-
1. Acess point rodando em servidor local (localhost) 172.0.0.1
2. Redirecionamento ( redireciona o alvo a pagina de captura de credenciais sempre que ele tentar se conectar a algum site )
3. Página de captura o mais fiel possível a tela de login do instagram
4. Página de admin (172.0.0.1/admin) e de creds (172.0.0.1/creds) para ver as credenciais capturadas sem precisar consultar o monitor serial, o que daria mais tabalho

# Para quem é esse script ?-
Para estudantes ou profissionais de segurança da informação que visam criar cenários de ataque usando engenharia social
é válido lembrar que: ESSE SCRIPT É FEiTO APENAS PARA FINS EDUCACIONAIS, QUAlQUER USO INDEVIDO É DE RESPONSABILIDADE DO USUÁRIO
