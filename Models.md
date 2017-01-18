##Models

class StudentContactDetails(models.Model):  
    stu_rollno =  models.CharField(max_length=12)  
    stu_firstname =  models.CharField(max_length=30)  
    stu_lastame =  models.CharField(max_length=30)  
    stu_streetAddress =  models.CharField(max_length=100)
    stu_city =  models.CharField(max_length=20)
    stu_district =  models.CharField(max_length=20)
    stu_state =  models.CharField(max_length=20)
    stu_pincode =  
    stu_homephone =  
    stu_mobilephone =  
    stu_emailid =  models.CharField(max_length=40)
class StudentPersonal(models.Model):  
     stu_rollno =  
     stu_fathername =  models.CharField(max_length=30)    
     stu_mothername =  models.CharField(max_length=30)  
     stu_dob =  
     stu_maritalstatus =  
     stu_hobbies =  models.CharField(max_length=100)  
     stu_languagesknown =  models.CharField(max_length=100)    
class StudentSkills(models.Model):  
     stu_rollno =   
     skill =  models.CharField(max_length=30)  
class StudentEduQualification(models.Model):  
     stu_rollno =  
     class =  models.CharField(max_length=15)
     institute =  models.CharField(max_length=30)
     board =  models.CharField(max_length=30)
     yearOfPass =  
     marksObtained =   
class StudentProjects(models.Model): 
     stu_rollno =  
     projectName =  models.CharField(max_length=50)
     technologiesUsed =  models.CharField(max_length=100)
     projectDescription =  models.CharField(max_length=300)
class StudentCertifications(models.Model):  
     stu_rollno =  
     certificateType =  
     event =  models.CharField(max_length=30)  
     heldOn =  
     heldAt =  models.CharField(max_length=30)  
     topic =   models.CharField(max_length=30)  
class StudentAwards(models.Model):
     stu_rollno =  
     wonAt =  models.CharField(max_length=30)  
     topic =  models.CharField(max_length=50)  
     wonOn =    
class StudentActivities(models.Model):  
    stu_rollno =  
    activity =  models.CharField(max_length=30)