<meta charset="utf-8">
# Library<br>

Oracle SQL and PL/SQL database implementation for managing library inventory, deliveries, and reader records. The schema defines eleven tables covering authors, titles with BLOB descriptions, physical book copies, corridor-rack-shelf storage locations, deliveries, readers, addresses, active borrows, and historical borrow records, with BEFORE INSERT OR UPDATE triggers on every table that maintain audit metadata and block manual modification of audit columns. Application logic is encapsulated in the RENTAL package, which provides overloaded record-based and scalar search, insert, and pick functions, input validation procedures, custom error codes bound with PRAGMA EXCEPTION_INIT, savepoint-isolated multi-item deliveries, and location-level locking via DBMS_LOCK to coordinate concurrent book placement across shelves, supported by PL/SQL test blocks and reporting queries.

pdb1MK1.sql - tables and triggers<br>
pdb1MK2.sql - RENTAL package specs<br>
pdb1MK3.sql - RENTAL package body<br>
pdb1MK4.sql - tests<br>
<br>

10.11.2022
Raport z tytulem itd.
https://docs.oracle.com/cd/B19306_01/server.102/b14357/ch6.htm

Tabele zapisujace informacje o dostawach i rozmieszczeniach
Raport o rozmieszczeniu po lokalizacjach wg id lub daty

02.11.2022:<br>
Poprawna obsluga wyjatkow w procedurze DELIVERY (pdb1MK3.sql linie 81 - 98)<br>
Dodanie tabel ADDRESSES, READERS, ADDRESSES_READERS, BORROWS, H_BORROWS (pdb1MK1.sql od linii 233)<br>
Dodanie procedur i funkcji zwiazanych z nowymi tabelami (pdb1MK3.sql od linii 848)<br>
<br>

12.10.2022:<br>
Dodano funkcje LOCK_LOCATION, RELEASE_LOCK_LOCATION oraz DELIVERY<br>
Test dzialania jest w pdb1MK4.sql<br>
<br>

29.09.2022:<br>
[ZROBIONE] nvl()<br>
[ZROBIONE] Sprawdzenie poprawnosci danych wejsciowych w funkcjach<br>
Probowalem uzyc dbms_lock (funkcje GET_LOCATION_LOCKHANDLE, LOCK_LOCATION, RELEASE_LOCATION)<br>
ale nie rozumiem, czy blokuja one cala baze czy jak to dziala, <br>
bo nie widze sposobu, zeby zablokowac w ten sposob konkretne rekordy.<br>
https://www.oreilly.com/library/view/oracle-built-in-packages/1565923758/ch04.html<BR>
<br>

29.09.2022: <br>
[ZROBIONE] 1. Triggery przerobic<br>
[ZROBIONE] 2. Exception przerobic<br>
