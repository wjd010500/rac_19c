**설치 환경**
- VirtualBox 7.0.18
- Oracle Enterprise Linux 8.9
- Oracle Grid 19.3
- Oracle Database 19.3

**서버 구성**<br>
VM 이름	  호스트 이름	  메모리	  어댑터1	      어댑터2	              구성 방법 <br>
rac1	    rac1	        8GB	    NAT 네트워크	  호스트 전용 어댑터	    리눅스 설치<br>
rac2	    rac2	        8GB	    NAT 네트워크	  호스트 전용 어댑터	    rac1 복제<br><br>

**스토리지**<br>
파일 이름	  용량	타입	    용도<br>
rac1.vdi	  50GB	Dynamic	  1번 서버의 시스템 영역<br>
rac2.vdi	  50GB	Dynamic	  2번 서버의 시스템 영역<br><br>

**공유 스토리지**<br>
파일 이름	용량	타입	              용도<br>
CRS1.vdi	1GB	  Fixed / Shareable	  CRS 저장 영역<br>
CRS2.vdi	1GB	  Fixed / Shareable	  CRS 저장 영역<br>
CRS3.vdi	1GB	  Fixed / Shareable	  CRS 저장 영역<br>
DATA.vdi	30GB	Fixed / Shareable	  Data 저장 영역<br>
FRA.vdi	20GB	  Fixed / Shareable	  Fast Recovery Area<br><br>

**네트워크**<br>
VM	  Public IP	  Private IP	    Virtual IP	SCAN IP<br>
rac1	10.0.2.15	  192.168.56.101	10.0.2.111	10.0.2.120<br>
rac2	10.0.2.16	  192.168.56.102	10.0.2.112	10.0.2.120<br><br>

**사용할 주소**<br>
이름	         주소<br>
ORACLE_BASE	    /u01/app/oracle<br>
ORACLE_HOME	    /u01/app/oracle/product/19c<br>
GRID_HOME	      /u01/app/grid/19c<br><br>
