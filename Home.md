
#F5#

##Links úteis:##



- [https://www.entrust.com/pt/resources/hsm/nshield-docs/f5-big-ip-integration-guide]
- [https://clouddocs.f5.com/cloud/public/v1/hyperv/hyperv_setup.html]



##VM 10.61.53.30##

HYPER V

**IP:**  10.61.53.169

Via ssh/terminal
**user:** root
**password:** dinamo@701

Via web console:
**Link:** [https://10.61.53.169:8443/](https://10.61.53.169:8443/xui/)
**user:** admin
**password:** dinamo@701


##Instalar o client##

1.  Copiar o link do rpm ultima versão em: https://downloads.dinamonetworks.io/latest/
2.  Fazer o download:

curl -O <caminho do rpm>

1. Instalar o rpm:

rpm -i v <path_rpm>


##Editar o Script##

 /etc/bigstart/scripts/pkcs11d
Adicionar as linhas abaixo na parte final do arquivo logo antes da linha # start the daemon de 


export DFENCE_PKCS11_IP=10.61.53.64
export DFENCE_PKCS11_USER=f5
export DFENCE_PKCS11_AUTO_RECONNECT=1
#export HSM_LOG_DIR=/root/logp11/
#export HSM_LOG_LEVEL=3

P.s.:  O <HSM_LOG_DIR> deve existir


Configura no webconsole do F5 o HSM



1.  System > Cerificate Management > HSM Management
2.  General Properties

**Vendor:** Auto
**PKCS11 Library Path:** /usr/lib64/libtacndp11.so


1. Add partition

**Name:** auto 
**Password:** <USER_PIN>
Clique em Add


1. No CLI console reinicie os serviços: pkcs11d  e tmm

tmsh restart sys service pkcs11d
tmsh restart sys service tmm


1. Confirmar que está tudo rodando:

bigstart status pkcs11d