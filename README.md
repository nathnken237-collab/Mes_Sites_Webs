<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Connexion – Entreprise</title>

  <!-- Bootstrap CSS -->
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet"
  >
  <link rel="stylesheet" href="Inscription.css">
</head>

<body class="bg-light d-flex flex-column min-vh-100">

  <!-- En-tête -->
  <header class="bg-white shadow-sm">
    <nav class="navbar navbar-expand-lg navbar-light container">
      <a class="navbar-brand fw-bold" href="#">
        <img src="logo.png" alt="Logo Entreprise" height="40" class="me-2">
        Entreprise
      </a>
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarNav"
        aria-controls="navbarNav"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#">Accueil</a></li>
          <li class="nav-item"><a class="nav-link" href="#">À propos</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Contact</a></li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- Section formulaire -->
  <main class="flex-grow-1 d-flex align-items-center justify-content-center py-5">
    <div class="card shadow-lg p-4 w-100" style="max-width: 420px; border-radius: 1rem;">
      <h2 class="text-center mb-4 fw-bold">Connexion</h2>

      <form action="" method="post">
        <!-- Nom -->
        <div class="mb-3">
          <label for="name" class="form-label">Nom</label>
          <input type="text" id="name" class="form-control" placeholder="Entrez votre nom" required>
        </div>

        <!-- Email -->
        <div class="mb-3">
          <label for="email" class="form-label">Email</label>
          <input type="email" id="email" class="form-control" placeholder="exemple@domaine.com" required>
        </div>

        <!-- Mot de passe -->
        <div class="mb-3">
          <label for="password" class="form-label">Mot de passe</label>
          <input type="password" id="password" class="form-control" placeholder="********" required>
        </div>

        <!-- Lien mot de passe oublié -->
        <div class="d-flex justify-content-end mb-3">
          <a href="#" class="text-decoration-none small">Mot de passe oublié ?</a>
        </div>

        <!-- Bouton -->
        <div class="d-grid">
          <button type="submit" class="btn btn-primary btn-lg">Se connecter</button>
        </div>

        <!-- Lien inscription -->
        <div class="text-center mt-3">
          <span class="small">Pas encore inscrit ?</span>
          <a href="#" class="ms-1 text-primary fw-semibold">Créer un compte</a>
        </div>
      </form>
    </div>
  </main>

  <!-- Pied de page -->
  <footer class="bg-dark text-light py-3 mt-auto">
    <div class="container text-center">
      <small>&copy; 2025 En
