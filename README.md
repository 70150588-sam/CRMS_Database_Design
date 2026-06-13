# CRMS_Database_Design
Database Criminal Record System (CRMS)
A relational database project built using PostgreSQL to manage criminal records, FIRs, cases, evidence, and police officers.

Tools Used

PostgreSQL
pgAdmin 4
Database Tables

police_officer — stores officer details and badge info
complainant — stores complainant personal info and statements
fir — First Information Reports linked to officers and complainants
crm_case — court cases linked to FIRs and investigating officers
criminal — criminal profiles with status tracking
criminal_fir — bridge table linking criminals to FIRs
evidence — evidence items linked to cases
repeat_offender — subtype for criminals with multiple offenses
first_time_offender — subtype for first-time criminals
Queries Included

All criminals with their FIRs and roles
Ongoing cases with investigating officer
FIR count per officer
Evidence for a specific case
Criminals linked to more than one FIR
FIRs filed in a date range with complainant details
Convicted cases with criminal details
Imprisoned criminals with their cases
Case distribution by type with percentage
Full criminal profile report
