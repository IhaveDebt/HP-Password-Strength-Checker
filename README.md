<?php
header("Content-Type: application/json");

class PasswordStrengthChecker {
    public function check($password) {
        $length = strlen($password);
        $score = 0;

        if ($length >= 8) $score++;
        if (preg_match('/[A-Z]/', $password)) $score++;
        if (preg_match('/[a-z]/', $password)) $score++;
        if (preg_match('/[0-9]/', $password)) $score++;
        if (preg_match('/[\W]/', $password)) $score++;

        $strength = ["Very Weak", "Weak", "Moderate", "Strong", "Very Strong"];
        return [
            "password" => str_repeat("*", $length),
            "length" => $length,
            "score" => $score,
            "strength" => $strength[$score],
            "timestamp" => date("Y-m-d H:i:s")
        ];
    }
}

$checker = new PasswordStrengthChecker();
echo json_encode($checker->check("MySecureP@ssw0rd123"), JSON_PRETTY_PRINT);
