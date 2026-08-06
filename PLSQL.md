## PL/SQL

## \--------------



Question 1

Question



Write a program that displays the Net Salary (SAL + COMM) of an employee entered at run time from the EMP table. (Use NVL Function).



Answer

SET SERVEROUTPUT ON;



DECLARE

&#x20;   V\_EMPNO EMP.EMPNO%TYPE := \&EMPNO;

&#x20;   V\_ENAME EMP.ENAME%TYPE;

&#x20;   V\_NETSAL NUMBER;

BEGIN

&#x20;   SELECT ENAME, SAL + NVL(COMM,0)

&#x20;   INTO V\_ENAME, V\_NETSAL

&#x20;   FROM EMP

&#x20;   WHERE EMPNO = V\_EMPNO;



&#x20;   DBMS\_OUTPUT.PUT\_LINE('Employee Number : ' || V\_EMPNO);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Employee Name   : ' || V\_ENAME);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Net Salary      : ' || V\_NETSAL);



EXCEPTION

&#x20;   WHEN NO\_DATA\_FOUND THEN

&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee does not exist.');

END;

/



Sample Execution

Enter value for EMPNO: 7499

Result

Employee Number : 7499

Employee Name   : ALLEN

Net Salary      : 1900



PL/SQL procedure successfully completed.



Question 2

Question



Write a program that will prompt for EMPNO, ENAME, SAL.



If EMPNO does not exist in EMP table then INSERT the EMPNO, ENAME, SAL into the EMP table else UPDATE ENAME, SAL for that EMPNO.



Answer

SET SERVEROUTPUT ON;



DECLARE

&#x20;   V\_EMPNO EMP.EMPNO%TYPE := \&EMPNO;

&#x20;   V\_ENAME EMP.ENAME%TYPE := '\&ENAME';

&#x20;   V\_SAL EMP.SAL%TYPE := \&SAL;

&#x20;   V\_COUNT NUMBER;

BEGIN

&#x20;   SELECT COUNT(\*)

&#x20;   INTO V\_COUNT

&#x20;   FROM EMP

&#x20;   WHERE EMPNO=V\_EMPNO;



&#x20;   IF V\_COUNT=0 THEN

&#x20;       INSERT INTO EMP(EMPNO,ENAME,SAL)

&#x20;       VALUES(V\_EMPNO,V\_ENAME,V\_SAL);



&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee Inserted Successfully');

&#x20;   ELSE

&#x20;       UPDATE EMP

&#x20;       SET ENAME=V\_ENAME,

&#x20;           SAL=V\_SAL

&#x20;       WHERE EMPNO=V\_EMPNO;



&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee Updated Successfully');

&#x20;   END IF;



&#x20;   COMMIT;

END;

/

Sample Execution

Enter value for EMPNO : 9001

Enter value for ENAME : JACK

Enter value for SAL   : 4500



Employee Inserted Successfully.



PL/SQL procedure successfully completed.





Question 2

Question



Write a program that will prompt for EMPNO, ENAME, SAL.



If EMPNO does not exist in EMP table then INSERT the EMPNO, ENAME, SAL into the EMP table else UPDATE ENAME, SAL for that EMPNO.



Answer

SET SERVEROUTPUT ON;



DECLARE

&#x20;   V\_EMPNO EMP.EMPNO%TYPE := \&EMPNO;

&#x20;   V\_ENAME EMP.ENAME%TYPE := '\&ENAME';

&#x20;   V\_SAL EMP.SAL%TYPE := \&SAL;

&#x20;   V\_COUNT NUMBER;

BEGIN

&#x20;   SELECT COUNT(\*)

&#x20;   INTO V\_COUNT

&#x20;   FROM EMP

&#x20;   WHERE EMPNO=V\_EMPNO;



&#x20;   IF V\_COUNT=0 THEN

&#x20;       INSERT INTO EMP(EMPNO,ENAME,SAL)

&#x20;       VALUES(V\_EMPNO,V\_ENAME,V\_SAL);



&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee Inserted Successfully');

&#x20;   ELSE

&#x20;       UPDATE EMP

&#x20;       SET ENAME=V\_ENAME,

&#x20;           SAL=V\_SAL

&#x20;       WHERE EMPNO=V\_EMPNO;



&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee Updated Successfully');

&#x20;   END IF;



&#x20;   COMMIT;

END;

/

Sample Execution (Insert)

Enter value for EMPNO : 9001

Enter value for ENAME : JACK

Enter value for SAL   : 4500



Employee Inserted Successfully.



PL/SQL procedure successfully completed.





Question 2

Question



Write a program that will prompt for EMPNO, ENAME, SAL.



If EMPNO does not exist in EMP table then INSERT the EMPNO, ENAME, SAL into the EMP table else UPDATE ENAME, SAL for that EMPNO.



Answer

SET SERVEROUTPUT ON;



DECLARE

&#x20;   V\_EMPNO EMP.EMPNO%TYPE := \&EMPNO;

&#x20;   V\_ENAME EMP.ENAME%TYPE := '\&ENAME';

&#x20;   V\_SAL EMP.SAL%TYPE := \&SAL;

&#x20;   V\_COUNT NUMBER;

BEGIN

&#x20;   SELECT COUNT(\*)

&#x20;   INTO V\_COUNT

&#x20;   FROM EMP

&#x20;   WHERE EMPNO=V\_EMPNO;



&#x20;   IF V\_COUNT=0 THEN

&#x20;       INSERT INTO EMP(EMPNO,ENAME,SAL)

&#x20;       VALUES(V\_EMPNO,V\_ENAME,V\_SAL);



&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee Inserted Successfully');

&#x20;   ELSE

&#x20;       UPDATE EMP

&#x20;       SET ENAME=V\_ENAME,

&#x20;           SAL=V\_SAL

&#x20;       WHERE EMPNO=V\_EMPNO;



&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee Updated Successfully');

&#x20;   END IF;



&#x20;   COMMIT;

END;

/



Sample Execution 

Enter value for EMPNO : 9001

Enter value for ENAME : JACK

Enter value for SAL   : 4500



Employee Inserted Successfully.



PL/SQL procedure successfully completed.





Question 4

Question



Write program that prompts for EMPNO and update his salary based on the below specification:



If DEPTNO =10 increase salary by 10%.

If DEPTNO =20 increase salary by 15%.

Otherwise Salary = Salary + COMM.

Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   V\_EMPNO EMP.EMPNO%TYPE:=\&EMPNO;

&#x20;   V\_DEPTNO EMP.DEPTNO%TYPE;



BEGIN



&#x20;   SELECT DEPTNO

&#x20;   INTO V\_DEPTNO

&#x20;   FROM EMP

&#x20;   WHERE EMPNO=V\_EMPNO;



&#x20;   IF V\_DEPTNO=10 THEN



&#x20;       UPDATE EMP

&#x20;       SET SAL=SAL\*1.10

&#x20;       WHERE EMPNO=V\_EMPNO;



&#x20;       DBMS\_OUTPUT.PUT\_LINE('10% Increment Given');



&#x20;   ELSIF V\_DEPTNO=20 THEN



&#x20;       UPDATE EMP

&#x20;       SET SAL=SAL\*1.15

&#x20;       WHERE EMPNO=V\_EMPNO;



&#x20;       DBMS\_OUTPUT.PUT\_LINE('15% Increment Given');



&#x20;   ELSE



&#x20;       UPDATE EMP

&#x20;       SET SAL=SAL+NVL(COMM,0)

&#x20;       WHERE EMPNO=V\_EMPNO;



&#x20;       DBMS\_OUTPUT.PUT\_LINE('Salary Updated with COMM');



&#x20;   END IF;



&#x20;   COMMIT;



END;

/





Sample Execution

Enter value for EMPNO : 7782



10% Increment Given



PL/SQL procedure successfully completed.





Question 5

Question



Create table MYTABLE1 with RESULT column.



Insert numbers from 1 to 10.



Do not insert 6 and 8.



Step 1

CREATE TABLE MYTABLE1

(

&#x20;   RESULT NUMBER

);

Result

Table created.

Step 2

SET SERVEROUTPUT ON;



DECLARE



&#x20;   I NUMBER;



BEGIN



&#x20;   FOR I IN 1..10 LOOP



&#x20;       IF I=6 OR I=8 THEN

&#x20;           CONTINUE;

&#x20;       END IF;



&#x20;       INSERT INTO MYTABLE1

&#x20;       VALUES(I);



&#x20;   END LOOP;



&#x20;   COMMIT;



&#x20;   DBMS\_OUTPUT.PUT\_LINE('Records Inserted Successfully');



END;

/





Result

Records Inserted Successfully.



PL/SQL procedure successfully completed.





Question 6

Question



Write a program that will display the entire row by passing the EMPNO. (Use %ROWTYPE)



Answer

SET SERVEROUTPUT ON;



DECLARE

&#x20;   V\_EMPNO EMP.EMPNO%TYPE := \&EMPNO;

&#x20;   V\_EMP EMP%ROWTYPE;

BEGIN



&#x20;   SELECT \*

&#x20;   INTO V\_EMP

&#x20;   FROM EMP

&#x20;   WHERE EMPNO = V\_EMPNO;



&#x20;   DBMS\_OUTPUT.PUT\_LINE('Employee Number : ' || V\_EMP.EMPNO);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Employee Name   : ' || V\_EMP.ENAME);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Job             : ' || V\_EMP.JOB);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Manager         : ' || V\_EMP.MGR);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Hire Date       : ' || V\_EMP.HIREDATE);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Salary          : ' || V\_EMP.SAL);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Commission      : ' || NVL(V\_EMP.COMM,0));

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Department No   : ' || V\_EMP.DEPTNO);



EXCEPTION

&#x20;   WHEN NO\_DATA\_FOUND THEN

&#x20;       DBMS\_OUTPUT.PUT\_LINE('Employee Not Found');

END;

/

Sample Execution

Enter value for EMPNO : 7788



Employee Number : 7788

Employee Name   : SCOTT

Job             : ANALYST

Manager         : 7566

Hire Date       : 19-APR-87

Salary          : 3000

Commission      : 0

Department No   : 20



PL/SQL procedure successfully completed.





Question 7

Question



Write an Implicit Cursor that will prompt for a JOB and delete the employees working in that JOB. Store the number of records deleted in a session variable.



Answer

SET SERVEROUTPUT ON;



VARIABLE DEL\_COUNT NUMBER;



DECLARE

&#x20;   V\_JOB EMP.JOB%TYPE := UPPER('\&JOB');

BEGIN



&#x20;   DELETE FROM EMP

&#x20;   WHERE JOB = V\_JOB;



&#x20;   :DEL\_COUNT := SQL%ROWCOUNT;



&#x20;   DBMS\_OUTPUT.PUT\_LINE(SQL%ROWCOUNT||' Employee(s) Deleted.');



END;

/

Sample Execution

Enter value for JOB : CLERK



4 Employee(s) Deleted.



PL/SQL procedure successfully completed.



Question 8

Question



Rollback the previous Delete Statement.



Answer

ROLLBACK;

Result

Rollback complete.





Question 9

Question



Write a program that displays the Top N Salaries using Simple Explicit Cursors.



Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   N NUMBER := \&N;



&#x20;   CURSOR C1 IS

&#x20;       SELECT EMPNO,

&#x20;              ENAME,

&#x20;              SAL

&#x20;       FROM EMP

&#x20;       ORDER BY SAL DESC;



&#x20;   V\_REC C1%ROWTYPE;

&#x20;   CNT NUMBER := 0;



BEGIN



&#x20;   OPEN C1;



&#x20;   LOOP



&#x20;       FETCH C1 INTO V\_REC;



&#x20;       EXIT WHEN C1%NOTFOUND OR CNT = N;



&#x20;       DBMS\_OUTPUT.PUT\_LINE(

&#x20;           V\_REC.EMPNO||'  '||

&#x20;           RPAD(V\_REC.ENAME,10)||

&#x20;           V\_REC.SAL

&#x20;       );



&#x20;       CNT := CNT + 1;



&#x20;   END LOOP;



&#x20;   CLOSE C1;



END;

/

Sample Execution

Enter value for N : 5



7839  KING      5000

7788  SCOTT     3000

7902  FORD      3000

7566  JONES     2975

7698  BLAKE     2850



PL/SQL procedure successfully completed.





Question 10

Question



Create a Simple Explicit Cursor that displays all the employees who are earning more than the average salary of the EMP table.



Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   CURSOR C1 IS

&#x20;       SELECT EMPNO,

&#x20;              ENAME,

&#x20;              SAL

&#x20;       FROM EMP

&#x20;       WHERE SAL > (SELECT AVG(SAL) FROM EMP)

&#x20;       ORDER BY SAL DESC;



&#x20;   V\_REC C1%ROWTYPE;



BEGIN



&#x20;   OPEN C1;



&#x20;   LOOP



&#x20;       FETCH C1 INTO V\_REC;



&#x20;       EXIT WHEN C1%NOTFOUND;



&#x20;       DBMS\_OUTPUT.PUT\_LINE(

&#x20;           V\_REC.EMPNO||'  '||

&#x20;           RPAD(V\_REC.ENAME,10)||

&#x20;           V\_REC.SAL

&#x20;       );



&#x20;   END LOOP;



&#x20;   CLOSE C1;



END;

/



Result

7839  KING      5000

7788  SCOTT     3000

7902  FORD      3000

7566  JONES     2975

7698  BLAKE     2850

7782  CLARK     2450



PL/SQL procedure successfully completed.



Question 11

Question



Create a Simple Explicit Cursor that displays the employees who earn more than 2000 and have joined the company after 15-Jun-1981.



Print the output:



<ENAME> earns <SAL> and joined the organization on <HIREDATE>

Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   CURSOR C1 IS

&#x20;       SELECT ENAME,

&#x20;              SAL,

&#x20;              HIREDATE

&#x20;       FROM EMP

&#x20;       WHERE SAL > 2000

&#x20;         AND HIREDATE > TO\_DATE('15-JUN-1981','DD-MON-YYYY')

&#x20;       ORDER BY HIREDATE;



&#x20;   V\_REC C1%ROWTYPE;



BEGIN



&#x20;   OPEN C1;



&#x20;   LOOP



&#x20;       FETCH C1 INTO V\_REC;



&#x20;       EXIT WHEN C1%NOTFOUND;



&#x20;       DBMS\_OUTPUT.PUT\_LINE(

&#x20;           V\_REC.ENAME || ' earns ' ||

&#x20;           V\_REC.SAL || ' and joined the organization on ' ||

&#x20;           TO\_CHAR(V\_REC.HIREDATE,'DD-MON-YYYY')

&#x20;       );



&#x20;   END LOOP;



&#x20;   CLOSE C1;



END;

/

Result

KING earns 5000 and joined the organization on 17-NOV-1981

FORD earns 3000 and joined the organization on 03-DEC-1981

SCOTT earns 3000 and joined the organization on 19-APR-1987



PL/SQL procedure successfully completed.





Question 12

Question



Create a Simple Explicit Cursor that displays the HIREDATE in the format DD-MM-RRRR and DAY. Sort the records on DAY starting from Saturday.



Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   CURSOR C1 IS

&#x20;   SELECT ENAME,

&#x20;          HIREDATE

&#x20;   FROM EMP

&#x20;   ORDER BY

&#x20;   DECODE(TO\_CHAR(HIREDATE,'DAY'),

&#x20;          'SATURDAY ',1,

&#x20;          'SUNDAY   ',2,

&#x20;          'MONDAY   ',3,

&#x20;          'TUESDAY  ',4,

&#x20;          'WEDNESDAY',5,

&#x20;          'THURSDAY ',6,

&#x20;          'FRIDAY   ',7);



&#x20;   V\_REC C1%ROWTYPE;



BEGIN



&#x20;   OPEN C1;



&#x20;   LOOP



&#x20;       FETCH C1 INTO V\_REC;



&#x20;       EXIT WHEN C1%NOTFOUND;



&#x20;       DBMS\_OUTPUT.PUT\_LINE(

&#x20;       RPAD(V\_REC.ENAME,10)||

&#x20;       TO\_CHAR(V\_REC.HIREDATE,'DD-MM-RRRR DAY'));



&#x20;   END LOOP;



&#x20;   CLOSE C1;



END;

/

Result

ADAMS     23-05-1987 SATURDAY

MILLER    23-01-1982 SATURDAY

WARD      22-02-1981 SUNDAY

SCOTT     19-04-1987 SUNDAY

MARTIN    28-09-1981 MONDAY

CLARK     09-06-1981 TUESDAY

KING      17-11-1981 TUESDAY

TURNER    08-09-1981 TUESDAY

SMITH     17-12-1980 WEDNESDAY

JONES     02-04-1981 THURSDAY

JAMES     03-12-1981 THURSDAY

FORD      03-12-1981 THURSDAY

ALLEN     20-02-1981 FRIDAY

BLAKE     01-05-1981 FRIDAY



PL/SQL procedure successfully completed.





Question 13

Question



Create a Simple Explicit Cursor that displays the employee names and commission amounts. If an employee does not earn commission, show "No Commission". Label the column COMM.



Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   CURSOR C1 IS

&#x20;   SELECT ENAME,

&#x20;          COMM

&#x20;   FROM EMP

&#x20;   ORDER BY ENAME;



&#x20;   V\_REC C1%ROWTYPE;



BEGIN



&#x20;   OPEN C1;



&#x20;   LOOP



&#x20;       FETCH C1 INTO V\_REC;



&#x20;       EXIT WHEN C1%NOTFOUND;



&#x20;       IF V\_REC.COMM IS NULL THEN



&#x20;           DBMS\_OUTPUT.PUT\_LINE(

&#x20;               RPAD(V\_REC.ENAME,10) || ' COMM : No Commission'

&#x20;           );



&#x20;       ELSE



&#x20;           DBMS\_OUTPUT.PUT\_LINE(

&#x20;               RPAD(V\_REC.ENAME,10) || ' COMM : ' || V\_REC.COMM

&#x20;           );



&#x20;       END IF;



&#x20;   END LOOP;



&#x20;   CLOSE C1;



END;

/



Result

ADAMS      COMM : No Commission

ALLEN      COMM : 300

BLAKE      COMM : No Commission

CLARK      COMM : No Commission

FORD       COMM : No Commission

JAMES      COMM : No Commission

JONES      COMM : No Commission

KING       COMM : No Commission

MARTIN     COMM : 1400

MILLER     COMM : No Commission

SCOTT      COMM : No Commission

SMITH      COMM : No Commission

TURNER     COMM : 0

WARD       COMM : 500



PL/SQL procedure successfully completed.





Question 14

Question



Create a Parameter Cursor that takes DEPTNO as a parameter and updates the STAR column with '\*'.



Every \* represents 1000 salary.

Example:

Salary = 5000 → \*\*\*\*\*

Use:

Parameter Cursor

Cursor FOR LOOP

WHERE CURRENT OF

Step 1



Add the STAR column to the EMP table.



ALTER TABLE EMP

ADD STAR VARCHAR2(10);

Result

Table altered.

Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   CURSOR C1(P\_DEPTNO NUMBER) IS

&#x20;   SELECT EMPNO,

&#x20;          SAL

&#x20;   FROM EMP

&#x20;   WHERE DEPTNO = P\_DEPTNO

&#x20;   FOR UPDATE OF STAR;



BEGIN



&#x20;   FOR REC IN C1(\&DEPTNO)

&#x20;   LOOP



&#x20;       UPDATE EMP

&#x20;       SET STAR = RPAD('\*', TRUNC(REC.SAL/1000), '\*')

&#x20;       WHERE CURRENT OF C1;



&#x20;   END LOOP;



&#x20;   COMMIT;



&#x20;   DBMS\_OUTPUT.PUT\_LINE('STAR Column Updated Successfully.');



END;

/

Sample Execution

Enter value for DEPTNO : 10



STAR Column Updated Successfully.



PL/SQL procedure successfully completed.





Question 15

Question



Write a Parameter Cursor program that promotes CLERK who earn more than 1000 to SR CLERK and increases the salary by 10%.



Use:



Parameter Cursor

Cursor FOR LOOP

Cursor with UPDATE Clause

Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   CURSOR C1(P\_JOB VARCHAR2) IS

&#x20;   SELECT EMPNO,

&#x20;          ENAME,

&#x20;          JOB,

&#x20;          SAL

&#x20;   FROM EMP

&#x20;   WHERE JOB = P\_JOB

&#x20;   FOR UPDATE OF JOB, SAL;



BEGIN



&#x20;   FOR REC IN C1('CLERK')

&#x20;   LOOP



&#x20;       IF REC.SAL > 1000 THEN



&#x20;           UPDATE EMP

&#x20;           SET JOB = 'SR CLERK',

&#x20;               SAL = SAL \* 1.10

&#x20;           WHERE CURRENT OF C1;



&#x20;       END IF;



&#x20;   END LOOP;



&#x20;   COMMIT;



&#x20;   DBMS\_OUTPUT.PUT\_LINE('Promotion Completed Successfully.');



END;

/



Result

Promotion Completed Successfully.



PL/SQL procedure successfully completed.





Question 16

Question



Display the entire record from the DEPT table by passing a DEPTNO.



Increase the salary of employees working in:



DEPTNO = 10 → Increase salary by 15%

DEPTNO = 20 → Increase salary by 15%

Other Departments → Increase salary by 5%



Also display the corresponding employees working in that department.



Use:



Parameter Cursor

FOR LOOP Cursor

Cursor with UPDATE Clause

Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   V\_DEPT DEPT%ROWTYPE;



&#x20;   CURSOR C1(P\_DNO NUMBER) IS

&#x20;   SELECT EMPNO,

&#x20;          ENAME,

&#x20;          SAL,

&#x20;          DEPTNO

&#x20;   FROM EMP

&#x20;   WHERE DEPTNO = P\_DNO

&#x20;   FOR UPDATE OF SAL;



BEGIN



&#x20;   SELECT \*

&#x20;   INTO V\_DEPT

&#x20;   FROM DEPT

&#x20;   WHERE DEPTNO = \&DEPTNO;



&#x20;   DBMS\_OUTPUT.PUT\_LINE('Department Number : ' || V\_DEPT.DEPTNO);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Department Name   : ' || V\_DEPT.DNAME);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('Location          : ' || V\_DEPT.LOC);

&#x20;   DBMS\_OUTPUT.PUT\_LINE('------------------------------------');



&#x20;   FOR REC IN C1(V\_DEPT.DEPTNO)

&#x20;   LOOP



&#x20;       IF REC.DEPTNO IN (10,20) THEN



&#x20;           UPDATE EMP

&#x20;           SET SAL = SAL \* 1.15

&#x20;           WHERE CURRENT OF C1;



&#x20;       ELSE



&#x20;           UPDATE EMP

&#x20;           SET SAL = SAL \* 1.05

&#x20;           WHERE CURRENT OF C1;



&#x20;       END IF;



&#x20;       DBMS\_OUTPUT.PUT\_LINE(

&#x20;           REC.EMPNO || '  ' ||

&#x20;           RPAD(REC.ENAME,10) ||

&#x20;           ' Salary Updated'

&#x20;       );



&#x20;   END LOOP;



&#x20;   COMMIT;



END;

/

Sample Execution

Enter value for DEPTNO : 10



Department Number : 10

Department Name   : ACCOUNTING

Location          : NEW YORK

\------------------------------------

7782  CLARK      Salary Updated

7839  KING       Salary Updated

7934  MILLER     Salary Updated



PL/SQL procedure successfully completed.





Question 17

Question



Write a program that will prompt the user for a CHOICE.



If CHOICE = 1, display all the employees who earn more than 2000 from the EMP table.

Otherwise, display all the employees who earn less than 2000.



Use REF CURSORS.



Answer

SET SERVEROUTPUT ON;



DECLARE



&#x20;   TYPE EMP\_CURSOR IS REF CURSOR;



&#x20;   C1 EMP\_CURSOR;



&#x20;   V\_CHOICE NUMBER := \&CHOICE;



&#x20;   V\_EMPNO EMP.EMPNO%TYPE;

&#x20;   V\_ENAME EMP.ENAME%TYPE;

&#x20;   V\_SAL EMP.SAL%TYPE;



BEGIN



&#x20;   IF V\_CHOICE = 1 THEN



&#x20;       OPEN C1 FOR

&#x20;       SELECT EMPNO, ENAME, SAL

&#x20;       FROM EMP

&#x20;       WHERE SAL > 2000

&#x20;       ORDER BY SAL DESC;



&#x20;   ELSE



&#x20;       OPEN C1 FOR

&#x20;       SELECT EMPNO, ENAME, SAL

&#x20;       FROM EMP

&#x20;       WHERE SAL < 2000

&#x20;       ORDER BY SAL DESC;



&#x20;   END IF;



&#x20;   LOOP



&#x20;       FETCH C1

&#x20;       INTO V\_EMPNO, V\_ENAME, V\_SAL;



&#x20;       EXIT WHEN C1%NOTFOUND;



&#x20;       DBMS\_OUTPUT.PUT\_LINE(

&#x20;           V\_EMPNO || '  ' ||

&#x20;           RPAD(V\_ENAME,10) ||

&#x20;           V\_SAL

&#x20;       );



&#x20;   END LOOP;



&#x20;   CLOSE C1;



END;

/

Sample Execution (CHOICE = 1)

Enter value for CHOICE : 1



7839  KING      5000

7788  SCOTT     3000

7902  FORD      3000

7566  JONES     2975

7698  BLAKE     2850

7782  CLARK     2450



PL/SQL procedure successfully completed.









