<?php include('class.php'); 
if (!empty($_POST))
{
  try
  {
    $connexion = new Connexion();

    $con_bd = $connexion->select_db();

    $login = mysqli_real_escape_string($con_bd, $_POST['login']);
    $password = mysqli_real_escape_string($con_bd, $_POST['password']);
    

    //tester si le login ou le mot de passe sont correctes; 
     $req_find = 'Select * from users where (email = "'.$login.'" or login = "'.$login.'") and password = "'.md5($password).'"';
     $Resulat_find = $connexion->TabResSQL($req_find);
     print_r($Resulat_find);
     if(!$Resulat_find){
         echo '<div class="alert alert-danger" style="text-align:center">
                    <strong>Login ou mot de passe incorrecte </strong> .
              </div>';
     }
     else {
     		session_start();
	        // On enregistre le login en session
	        $_SESSION['login'] = $login;

	        // On redirige vers le fichier accueil.php
	        header('Location: accueil.php');
	        exit();

    	}
  }catch (MySQLExeption $e)
  {
    echo $e -> RetourneErreur();
  }
     }
if(isset($_SESSION['error']) || isset($_GET['error'])){

	 echo '<div class="alert alert-danger" style="text-align:center">
                    <strong>Page introuvable</strong> .
              </div>';

}

?>

<!DOCTYPE html>
<html>
<head>
    <title>TEST</title>

    <link href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css" rel="stylesheet">
    <script type="text/javascript" src="https://code.jquery.com/jquery-3.2.1.min.js"></script>
    <script src="//maxcdn.bootstrapcdn.com/bootstrap/3.3.4/js/bootstrap.min.js"></script>

</head>
<body>
    <div class="container">
        <div class="row">
            <div class="col-sm-8 col-sm-offset-2">
                <div class="page-header">
                    <h2>Connexion</h2>
                </div>

                <form id="defaultForm" method="post" class="form-horizontal" action="index.php">
                 
                    <div class="form-group">
                        <label class="col-sm-3 control-label">Login</label>
                        <div class="col-sm-5">
                            <input type="text" class="form-control" name="login" placeholder="Login" required/>
                        </div>
                    </div>


                    <div class="form-group">
                        <label class="col-sm-3 control-label">Mot de passe</label>
                        <div class="col-sm-5">
                            <input type="password" class="form-control" name="password" placeholder="***********" required/>
                        </div>
                    </div>

                   
                    <div class="form-group">
                        <div class="col-sm-3 col-sm-offset-3">
                            <button type="submit" class="btn btn-success" name="signup" value="Sign up">Connexion</button>
                        </div>


                         <div class="col-sm-3 col-sm-offset-0">
                            <a href="inscription.php" class="btn ">Inscription</a>
                        </div>

                    </div>

                  
                </form>
            </div>
        </div>
    </div>

</body>
</html>
