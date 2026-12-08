create database healthcare;
use healthcare;

create table Diagnoses(
diagnosisID int primary key,
diagnosisName varchar(255)
);


create table outcome(
outcomeID int primary key,
outcomeName varchar(255)
);


create table patients(
patientID int primary key,
name varchar(255)
);

alter table patients
add column age int,
add column gender char(1),
add column diagnosisID int,
add column AdmissionDate Date,
add column DischargeDate Date,
add column OutcomeID int,
add column treatmentcost decimal(10,2),
add foreign key (DiagnosisID) references diagnoses(DiagnosisID),
add foreign key (outcomeID) references Outcome(OutcomeID);



create table labs(
Labid int primary key,
patientId int,
TestName Varchar(255),
Result decimal(10,2),
NormalRange varchar(255),
foreign key (patientId) references patients(patientId));



select*from diagnoses;
select*from outcome;
select*from patients;
select*from labs;
show tables;


-- Retrieve Detailed Patient Lab Hisory --
SELECT 
    p.patientid,
    p.name,
    d.diagnosisname,
    o.outcomename,
    l.testname,
    l.result,
    l.normalrange
FROM patients p
JOIN diagnoses d 
    ON p.diagnosisid = d.diagnosisid
JOIN outcome o 
    ON p.outcomeid = o.outcomeid
JOIN labs l 
    ON p.patientid = l.patientid
ORDER BY p.patientid, l.testname;
