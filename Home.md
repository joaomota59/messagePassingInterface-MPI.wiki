# Message Passing Interface - MPI

## Montagem do Cluster

* Abra o **Oracle VM VirtualBox**
* Clique [aqui](https://drive.google.com/file/d/1Ls0aK9VIoZbdWka1UbynlR1Z9GjzfwRQ/view?usp=sharing) para fazer o download das máquinas virtuais já configuradas.
* Faça a instalação das máquinas virtuais Linux.
* Selecione uma das máquinas, vá em configurações > Pastas Compartilhadas > Acrescenta uma nova pasta compartilhada
* Selecione uma pasta sua do Windows que será compartilhada com o SO do Linux
* Desmarque a opção apenas leitura e marque a opção montar automaticamente e a opção tornar permanente
* Salve todas essas configurações
<!--Colocar imagem aqui-->
* Repita os três últimos processos descritos aqui para as outras máquinas que foram baixadas. 
* Utilize essa mesma pasta, que foi compartilhada com cada máquina virtual, para colocar o arquivo **MPI.py**
* Abra cada máquina virtual
* **Login**: aluno **Senha**: 123456 
```bash
#Comandos:
ssh hostname #nome da maquina atual
su - mpiuser #fazer esse comando na maquina 1
ssh maq2 #ssh nomeDaMaquina fazer esse comando para acessar remotamente o terminal das outras maquinas
exit #para sair da maquina remota que foi acessada
```
* Nas máquinas 2, 3 e 4 faça:
```bash
sudo su - 
mount -t nfs maq1:/home/mpiuser/cloud /home/mpiuser/cloud #a pasta cloud da maq1 será compartilhada com as outras maquinas
```

