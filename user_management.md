CREATE USER 'contributor'@'localhost' IDENTIFIED BY 'securePass123';
GRANT SELECT, INSERT ON xpert_db.* TO 'contributor'@'localhost';
