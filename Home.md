PT -BR 

-----

# whatlicense

**IMPORTANTE -- Este é um projeto de pesquisa experimental sem suporte ativo.**

Ele funcionou com o punhado de alvos de 32 bits que consegui obter, mas não tenho como testar o quão bem ele se generaliza além disso. Definitivamente, não funcionará em alvos de 64 bits em sua forma atual, mas o código de verificação usado para eles é descompactado em um endereço baixo, então pode não ser necessária uma reescrita completa.

Se esta é uma área na qual você deseja dedicar algum tempo, sinta-se à vontade para reutilizar qualquer coisa aqui como ponto de partida, mas tudo é apresentado como está, sem garantias ou suporte.

# visão geral

Conjunto de ferramentas completo para extrair segredos do WinLicense de um programa protegido e, em seguida, iniciá-lo, contornando todas as etapas de verificação, utilizando uma ferramenta Intel PIN e um construtor de arquivos de licença.

Para uma análise técnica completa de tudo o que essas ferramentas estão fazendo nos bastidores, consulte [tech\_details.pdf](https://www.google.com/search?q=[tech_details.pdf](https://www.google.com/search?q=tech_details.pdf))

Não tenho receios em divulgar isso porque você ainda precisa do iniciador (launcher) para a execução final, então isso não pode ser usado para criar binários "crackeados" redistribuíveis. Isso é útil para programas mais antigos em que o fabricante não está mais disponível para solicitar um arquivo de licença, já que o mecanismo de verificação parece ter permanecido inalterado por pelo menos uma década. É também uma curiosidade acadêmica, pois o esquema de proteção é extraordinariamente complexo, envolvendo múltiplas camadas de descriptografia que estão embutidas em virtualização.

Tentei testar isso em programas protegidos com o maior número possível de versões diferentes do WL, usando o mecanismo de virtualização e o esquema de licença padrão (ou seja, programas que usam arquivos *regkey.dat*, não os esquemas *SmartLicense* ou de chave de registro, mas estes são os padrões que você encontrará na grande maioria das vezes). É difícil encontrar versões mais antigas de seu software de proteção, então se você estiver encontrando problemas, ou encontrar demos de algumas de suas versões mais antigas, ou puder me indicar mais produtos que o empregam comercialmente, me avise para que eu possa generalizar isso o máximo possível.

Nem eu nem este projeto somos de forma alguma endossados ou afiliados à Oreans WinLicense ou à Intel PIN. Nenhum código-fonte foi visto e todas as ferramentas foram construídas exclusivamente por meio de engenharia reversa, portanto, não há conteúdo protegido por direitos autorais em nenhum lugar.

A ferramenta de construção de arquivos de licença **wl-lic** inclui a [[libtommath](https://github.com/libtom/libtommath)](https://github.com/libtom/libtommath), que foi declarada livre de restrições (Unlicense) no momento da publicação, e não coloco mais restrições à sua capacidade de reutilizar, redistribuir, modificar, etc., qualquer parte deste projeto. No entanto, não ofereço nenhuma garantia sobre nada disso, então eu não o colocaria em nada de missão crítica sem testes completos.

# compilação

Adicione o diretório raiz do **whatlicense** ao seu diretório de ferramentas do Intel PIN (ex: C:\\pin\\source\\tools\\whatlicense), abra o **whatlicense.sln** com o Visual Studio e escolha o ambiente de compilação que corresponde à versão do Pin que você está usando ("Pin 3.26" para versões até 3.26 ou "Pin 3.27+" para versões 3.27 e mais recentes.)

Atualmente, apenas x86 é suportado.

Um diretório **/bin** será criado contendo os executáveis compilados.

Se você tiver problemas com isso, certifique-se de que está compilando de dentro do seu diretório de ferramentas do PIN e, se realmente tiver problemas, o **wl-lic** é apenas um projeto *C++ Console*, e você pode compilar o **wl-extract** simplesmente esvaziando uma cópia do **MyPinTool** que vem com o PIN e substituindo seu código pelo do **wl-extract**.

# uso

O processo geral é primeiro construir um arquivo de licença fictício (dummy), que é internamente consistente (layout e checksums corretos), mas é construído com chaves arbitrárias que não são válidas para o programa protegido. Isso é feito executando o **wl-lic**:

```
wl-lic -d regkey.dat -r regkey.rsa
```

Isso produzirá o *regkey.dat*, que é o nosso arquivo de licença fictício, e o *regkey.rsa*, que contém informações sobre as chaves públicas RSA associadas necessárias para descriptografá-lo e verificá-lo.

Em seguida, o **wl-extract** é iniciado via PIN, fornecendo os arquivos que acabamos de gerar e o caminho para o programa protegido. Você pode usar **-o** para especificar o arquivo de log e, se já souber o ID de hardware (**HWID**) que o WL gera para você, pode usar a opção **-s** para evitar procurá-lo em mensagens de erro, o que é muito mais rápido, pois pode encerrar o programa assim que extrair todo o resto. O seu **HWID** será semelhante a *0123-4567-89AB-CDEF-FEDC-BA98-7654-3210*. Geralmente, ele será fornecido a você durante as mensagens de aviso (nag messages) ao tentar executar o programa sem uma licença, ou onde quer que você normalmente vá para tentar registrá-lo, já que o desenvolvedor precisaria dele para criar uma licença para você.

```
C:\pin\pin.exe -t wl-extract.dll -d regkey.dat -r regkey.rsa -o logfile -s -- C:\[caminho]\protected.exe
```

Isso iniciará o programa protegido e começará a percorrer as etapas de verificação, contornando-as e extraindo e calculando os valores corretos. Você pode monitorar o arquivo de log durante este processo para obter atualizações de progresso razoavelmente detalhadas. Quando terminar, ele deve gerar uma string **main\_hash** perto do final do log. Será uma longa string alfanumérica começando com *aaaa...*

Agora podemos construir uma nova licença usando o seu **main\_hash** e **HWID** extraídos, o que produzirá um arquivo de licença construído com todas as chaves corretas, exceto as chaves RSA, que atualmente não há como superar:

```
wl-lic -h HWID -m main_hash -d regkey2.dat -r regkey2.rsa
```

Finalmente, este arquivo de licença pode ser usado para iniciar o programa original usando a opção **-l** (L minúsculo):

```
C:\pin\pin.exe -t wl-extract.dll -d regkey2.dat -r regkey2.rsa -o logfile -l -- C:\[caminho]\protected.exe
```

E ele deve abrir normalmente nesse ponto. O iniciador contorna o RSA, mas pula o resto das etapas de extração anteriores e então deixa o programa ser executado normalmente a partir desse ponto. Como a licença é construída com todas as chaves corretas agora, a verificação deve passar e o programa deve ser iniciado.

# problemas conhecidos

Ainda não descobri como desanexar completamente o iniciador após o desvio do RSA. O `PIN_Detach()` inicia um processo externo que se conecta como um depurador para remover completamente a estrutura do PIN e aciona as proteções anti-depuração. Não é tão simples quanto apenas implementar as técnicas do ScyllaHide, porque o PEB precisa ser corrigido depois que o processo externo do PIN se anexa, depois que perdemos a capacidade de instrumentação. Teremos que escrever alguns patches permanentes que possam detectar e lidar com isso.

Toda a instrumentação é removida após o desvio do RSA, o que permite que o programa seja executado razoavelmente rápido, mas ele ainda está rodando em modo JIT em vez de nativamente, o que não é o ideal.

Mais ideal seria aplicar um patch permanente nas chaves públicas RSA no executável, para que o iniciador não seja necessário, mas isso exigirá um esforço igualmente monumental a este, com a necessidade de entender todas as rotinas de descompactação e verificação de integridade.

As ferramentas Pin geralmente não disparam os alarmes anti-depuração do WinLicense, mas parece ser um pouco imprevisível após testes mais amplos. Atualmente, estou trabalhando para adicionar a injeção do **ScyllaHide** e do **Themidie**, o que deve mitigar esse problema durante a extração, embora um trabalho mais extenso seja provavelmente necessário para tornar possível a anexação do depurador ao processo em execução.

Embora todo o processo de compilação tenha sido generalizado o máximo possível, existem pequenas diferenças entre programas protegidos com versões diferentes e até mesmo entre programas protegidos por versões comerciais e de demonstração. Não há uma lista oficial de programas protegidos com ele e versões mais antigas, mesmo do software de proteção de demonstração, são difíceis de encontrar, então é difícil testar isso completamente e pode não funcionar em todos os programas protegidos. Se não estiver funcionando em algo, me indique para que eu possa ver o que está acontecendo.

Alguns dos valores de hash e chave que os arquivos de licença implementam nunca pareceram ser verificados durante os testes, e licenças válidas puderam ser construídas com valores completamente arbitrários para eles, mesmo em produtos disponíveis comercialmente. Eles podem tê-los colocado e nunca se preocupado em implementar a verificação. Há uma certa aleatoriedade no formato da licença que me levaria a não me surpreender com isso, mas é desconcertante, pois pode haver versões por aí que verificam isso e eu não tenho como saber como elas funcionam ainda.

Como antes, não pirateie coisas. Você terá que usar o iniciador toda vez que o executar e ele terá que rodar em modo JIT o tempo todo. Isso deve permitir que você entre e tenha a chance de avaliar adequadamente a versão completa de algo, mas se você quiser a melhor experiência, terá que pagar por ela.