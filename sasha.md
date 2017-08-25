        [HttpPost]
        public ActionResult Create(Utilisateur u)
        {
            if (ModelState.IsValid)
            {
                Utilisateur.creer(u);
                return RedirectToAction("Index", "Home");
            }
            else
                return View(u);
        }