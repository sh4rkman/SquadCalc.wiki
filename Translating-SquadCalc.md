<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Installation-&-Code-tour">Installation</a>
    <br><br>
    <img src="https://github.com/user-attachments/assets/213fe62a-cfca-4921-bfea-ecca792b7d26">
</p>


Thank you for your interest in contributing to SquadCalc! You can help by adding support for new languages or by correcting existing translations. Here’s how you can get involved:


***


# Adding/correcting a Language

### 1. **Fork the Repository**

* Go to the [SquadCalc repository](https://github.com/sh4rkman/SquadCalc) on GitHub.
* Click on the “Fork” button to create a copy of the repository under your GitHub account.

### 2. **Create Locale Files**

* Navigate to the `/public/locales/` directory in your forked repository.
* Create a new folder for your language using the appropriate [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). For example, for Spanish, create a folder named `es`.

![image](https://github.com/user-attachments/assets/15ed9fbf-d299-46f8-aaf1-28e432d008d4)



* Add the new language to the `App.supportedLanguages` object in `App.js` options :

![image](https://github.com/user-attachments/assets/8a55d7b5-64b9-4490-abe8-4e667916e6c2)

* Inside your new language folder, create a copy of the `/public/locales/en/*.json` files
* Translate the text to your language.

![image](https://github.com/user-attachments/assets/08a9f139-d64f-4758-8270-b32bf353d9f6)



### 3. **Commit Your Changes**

* Save your changes and commit them to your fork with a descriptive message, such as “Add Spanish translations”.
* Go to the original SquadCalc repository and click on “New Pull Request”.
* Select your fork and the branch with your translations, then click on “Create Pull Request”.

# Not into dev ?

You can also simply open an Issue: Go to the [Issues](https://github.com/sh4rkman/SquadCalc/issues) tab in the SquadCalc repository and click on “New Issue”. Provide details about the language you want to add or the corrections needed.

Thank you for helping make SquadCalc accessible to everyone!

<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Installation-&-Code-tour">Installation</a>
</p>
