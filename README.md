# CMP6202 Coursework – SMS Spam Detection

This project compares machine learning models that classify SMS messages as
spam or legitimate (`ham`). It uses TF–IDF to represent the message text and
selects the final model using the F1 score for the spam class.

## Dataset

The project uses the [SMS Spam Collection](https://doi.org/10.24432/C5CC84)
from the UCI Machine Learning Repository, licensed under CC BY 4.0.
The [data folder](data/) contains the copy used in this project.

## Final results

The optimised linear SVM achieved an F1 score of 0.941 for spam on the
held-out test set. It detected 119 of 130 spam messages and incorrectly
flagged 4 of 904 legitimate messages.
