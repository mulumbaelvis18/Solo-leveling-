using UnityEngine;

public class PlayerStats : MonoBehaviour
{
    public int level = 1;
    public int experience = 0;
    public int experienceToNextLevel = 100;

    public int strength = 5;
    public int agility = 5;
    public int cognition = 5;
    public int resilience = 5;
    public int entropy = 0; // special stat

    void Update()
    {
        // Debug: press L to gain XP
        if (Input.GetKeyDown(KeyCode.L))
        {
            GainExperience(50);
        }
    }

    public void GainExperience(int amount)
    {
        experience += amount;

        if (experience >= experienceToNextLevel)
        {
            LevelUp();
        }
    }

    void LevelUp()
    {
        level++;
        experience = 0;
        experienceToNextLevel += 50;

        strength += 2;
        agility += 2;
        cognition += 1;
        resilience += 2;
        entropy += 1;

        Debug.Log("LEVEL UP! Now level: " + level);
    }
}
using UnityEngine;

public class SystemManager : MonoBehaviour
{
    public string currentQuest;
    public bool questCompleted = false;

    void Start()
    {
        GenerateDailyQuest();
    }

    void GenerateDailyQuest()
    {
        currentQuest = "Survive with low HP for 10 seconds";
        Debug.Log("SYSTEM QUEST: " + currentQuest);
    }

    public void CompleteQuest()
    {
        questCompleted = true;
        Debug.Log("Quest Completed! Reward Granted.");

        FindObjectOfType<PlayerStats>().GainExperience(100);
    }

    public void FailQuest()
    {
        Debug.Log("Quest Failed! Penalty Applied.");
        // You can add debuffs here
    }
}using UnityEngine;

public class Enemy : MonoBehaviour
{
    public int health = 50;

    public void TakeDamage(int damage)
    {
        health -= damage;

        if (health <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        Debug.Log("Enemy defeated!");

        FindObjectOfType<PlayerStats>().GainExperience(30);
        Destroy(gameObject);
    }
}using UnityEngine;

public class PlayerCombat : MonoBehaviour
{
    public int baseDamage = 10;

    void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            Attack();
        }
    }

    void Attack()
    {
        RaycastHit hit;

        if (Physics.Raycast(Camera.main.transform.position, Camera.main.transform.forward, out hit, 100))
        {
            Enemy enemy = hit.transform.GetComponent<Enemy>();

            if (enemy != null)
            {
                enemy.TakeDamage(baseDamage);
            }
        }
    }
}
