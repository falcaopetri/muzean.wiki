# Apresentação Geral

A ideia surgiu a partir da afinidade musical dos integrantes do grupo, já que um dos alunos trabalha com produção de música eletrônica, outros dois tocam violão clássico e o último toca clarinete. 

É uma linguagem de especificação que foi criada com o intuito de simplificar a criação de midi’s (Musical Instrument Digital Interface - é um protocolo que armazena informações como figuras musicais, suas posições na pauta, a intensidade, o panning* e a frequência)  tornando sua construção literal, uma vez que para “escrever” um midi é necessário uso de um instrumento midi. Eles podem ser usados por DAW’s - Digital Audio Workstations - para mapearem instrumentos.

A finalidade da linguagem é auxiliar um produtor musical em seu processo criativo quando esse estiver sem acesso a um editor midi gráfico. Além disso ainda há a verificação do campo harmônico da composição, impedindo que o produtor/artista erre o tom de sua produção.

#Aplicação Pretendida

A linguagem será utilizada como um facilitador para a geração e teste de possíveis composições, uma vez que, a partir de informações musicais como figuras musicais, tom, escala, deslocamento de oitavas, transposição e tamanho do compasso será gerado um arquivo midi com a composição desejada. Essas informações serão inseridas em forma de código no compilador respeitando as regras definidas na gramática. 

Ocorrerá então a verificação das figuras musicais da composição para ver se elas estão dentro do campo harmônico especificado, o qual se encontra no cabeçalho do arquivo e é identificado pelo tom e pela escala (só haverá a verificação das escalas Major e Minor de cada figura musical).

Após a verificação, será gerado um código intermediário em Python, por meio da biblioteca [MIDIUtil](https://pypi.python.org/pypi/MIDIUtil/1.1.1), e a partir desse código, o arquivo midi.

# Dificuldades Encontradas

As dificuldades encontradas foram relacionadas ao uso da biblioteca [MIDIUtil](https://pypi.python.org/pypi/MIDIUtil/1.1.1), a qual é utilizada no código intermediário que por sua vez gerará o arquivo midi. Outra dificuldade relaciona-se com a análise dos acordes presentes no campo harmônico da composição e, por último, com a transposição das notas de acordo com as flags passadas no cabeçalho.