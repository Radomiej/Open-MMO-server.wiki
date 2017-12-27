This is list the UDP events thats client can send.

Opis datagramu i protokołu: [[Datagram|Datagram]]

### Wykaz zdarzeń UDP:

0 - Zdarzenia systemowe, zarezerwowane na wewnętrzne potrzeby biblioteki.

1 - Zdarzenia użytkownika z potwierdzeniem odbioru. ACK

2 - Zdarzenie utworzenia obiektu

3 - Aktualizacja Input

4 - Aktualizacja Physic

5 - Aktualizacja Geo

6 - Send AttackEvent

### UDP type 0:
[kind of system event: int][rest data : byte[]]

### UDP type 1:
[kind of ACK event: int][rest data : byte[]]

### UDP type 2:
[kind of character: int][positionX: float][positionY: float][positionZ: float][rotationX: float][rotationY: float][rotationZ: float]

### UDP type 3:
[inputHorizontal: float][inputVertical: float][inputJump: float]

### UDP type 4:
[velocityX: float][velocityY: float][velocityZ: float][time: int]

### UDP type 5:
[positionX: float][positionY: float][positionZ: float][rotationX: float][rotationY: float][rotationZ: float]