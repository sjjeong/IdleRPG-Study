# Unity 2D 개발 가이드

## 프로젝트 구조

```
Assets/
├── Scripts/
│   ├── Core/              # 핵심 시스템 (게임 매니저, 이벤트 시스템 등)
│   ├── Managers/          # 각종 매니저 클래스
│   ├── Characters/        # 플레이어, 적, NPC 관련
│   │   ├── Player/
│   │   ├── Enemies/
│   │   └── NPCs/
│   ├── Items/             # 아이템, 인벤토리 시스템
│   ├── UI/                # UI 관련 스크립트
│   ├── Systems/           # 게임 시스템 (전투, 퀘스트 등)
│   ├── Data/              # ScriptableObject, 데이터 클래스
│   └── Utils/             # 유틸리티, 헬퍼 클래스
├── Prefabs/
│   ├── Characters/
│   ├── UI/
│   ├── Items/
│   └── Effects/
├── Scenes/
│   ├── Main.unity
│   ├── GamePlay.unity
│   └── UI/
├── Resources/             # Resources.Load로 로드할 리소스
├── Sprites/
│   ├── Characters/
│   ├── UI/
│   ├── Items/
│   └── Environment/
├── Animations/
├── Audio/
│   ├── BGM/
│   └── SFX/
├── Materials/
└── Settings/              # 게임 설정 ScriptableObjects
```

## 네이밍 컨벤션

### 파일 및 클래스
- **PascalCase** 사용
- 명확하고 설명적인 이름 사용
```csharp
// Good
public class PlayerController : MonoBehaviour
public class InventoryManager : MonoBehaviour
public class EnemyAI : MonoBehaviour

// Bad
public class player : MonoBehaviour
public class Mgr : MonoBehaviour
```

### 변수
- **camelCase** 사용 (private, local)
- **PascalCase** 사용 (public, protected)
- **_camelCase** 사용 (private 필드, 선택적)

```csharp
public class Example : MonoBehaviour
{
    // Public 변수
    public int MaxHealth;
    public float MoveSpeed;

    // Private 변수 (직렬화)
    [SerializeField] private int currentHealth;
    [SerializeField] private float jumpForce;

    // Private 변수
    private bool isGrounded;
    private Transform targetTransform;

    // Constants
    private const int MAX_INVENTORY_SIZE = 20;
    private const string PLAYER_TAG = "Player";
}
```

### 메서드
- **PascalCase** 사용
- 동사로 시작

```csharp
public void TakeDamage(int damage)
private void UpdateHealthUI()
protected virtual void OnDeath()
```

### 이벤트 및 델리게이트
- **PascalCase** 사용
- `On` 접두사 사용 권장

```csharp
public event Action OnPlayerDeath;
public event Action<int> OnHealthChanged;
public delegate void ItemPickedUpHandler(Item item);
```

## 코딩 스타일

### MonoBehaviour 라이프사이클 순서
```csharp
public class PlayerController : MonoBehaviour
{
    // 1. 필드 (public -> serialized private -> private)
    public float MoveSpeed = 5f;

    [SerializeField] private Rigidbody2D rb;
    [SerializeField] private Animator animator;

    private Vector2 moveInput;
    private bool isJumping;

    // 2. 프로퍼티
    public bool IsAlive { get; private set; }

    // 3. Unity 라이프사이클 메서드
    private void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    private void Start()
    {
        IsAlive = true;
    }

    private void Update()
    {
        HandleInput();
    }

    private void FixedUpdate()
    {
        Move();
    }

    // 4. Public 메서드
    public void TakeDamage(int damage)
    {
        // Implementation
    }

    // 5. Private 메서드
    private void HandleInput()
    {
        // Implementation
    }

    private void Move()
    {
        // Implementation
    }
}
```

### 싱글톤 패턴
```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
        DontDestroyOnLoad(gameObject);
    }
}
```

### ScriptableObject 사용
```csharp
// 데이터 정의
[CreateAssetMenu(fileName = "NewItem", menuName = "Game/Item")]
public class ItemData : ScriptableObject
{
    public string ItemName;
    public Sprite Icon;
    public int MaxStackSize;
    public ItemType Type;
}

public enum ItemType
{
    Consumable,
    Equipment,
    QuestItem
}
```

### 이벤트 시스템
```csharp
// 이벤트 정의
public class GameEvents : MonoBehaviour
{
    public static GameEvents Instance { get; private set; }

    public event Action<int> OnScoreChanged;
    public event Action<float> OnHealthChanged;
    public event Action OnGameOver;

    private void Awake()
    {
        Instance = this;
    }

    public void TriggerScoreChanged(int newScore)
    {
        OnScoreChanged?.Invoke(newScore);
    }
}

// 이벤트 구독
public class UIManager : MonoBehaviour
{
    private void OnEnable()
    {
        GameEvents.Instance.OnScoreChanged += UpdateScoreUI;
    }

    private void OnDisable()
    {
        GameEvents.Instance.OnScoreChanged -= UpdateScoreUI;
    }

    private void UpdateScoreUI(int score)
    {
        // Update UI
    }
}
```

### 코루틴 사용
```csharp
public class Example : MonoBehaviour
{
    private Coroutine damageCoroutine;

    public void StartDamageOverTime()
    {
        if (damageCoroutine != null)
        {
            StopCoroutine(damageCoroutine);
        }
        damageCoroutine = StartCoroutine(DamageOverTimeCoroutine());
    }

    private IEnumerator DamageOverTimeCoroutine()
    {
        for (int i = 0; i < 5; i++)
        {
            TakeDamage(10);
            yield return new WaitForSeconds(1f);
        }
        damageCoroutine = null;
    }
}
```

## 성능 최적화 팁

### GetComponent 캐싱
```csharp
// Bad
private void Update()
{
    GetComponent<Rigidbody2D>().velocity = Vector2.zero;
}

// Good
private Rigidbody2D rb;

private void Awake()
{
    rb = GetComponent<Rigidbody2D>();
}

private void Update()
{
    rb.velocity = Vector2.zero;
}
```

### 태그 비교
```csharp
// Bad
if (other.gameObject.tag == "Player")

// Good
if (other.CompareTag("Player"))
```

### Object Pooling
```csharp
public class ObjectPool : MonoBehaviour
{
    [SerializeField] private GameObject prefab;
    [SerializeField] private int poolSize = 10;

    private Queue<GameObject> pool;

    private void Awake()
    {
        pool = new Queue<GameObject>();

        for (int i = 0; i < poolSize; i++)
        {
            GameObject obj = Instantiate(prefab);
            obj.SetActive(false);
            pool.Enqueue(obj);
        }
    }

    public GameObject Get()
    {
        if (pool.Count == 0)
        {
            GameObject obj = Instantiate(prefab);
            return obj;
        }

        GameObject pooledObj = pool.Dequeue();
        pooledObj.SetActive(true);
        return pooledObj;
    }

    public void Return(GameObject obj)
    {
        obj.SetActive(false);
        pool.Enqueue(obj);
    }
}
```

### Update 최적화
```csharp
// 매 프레임 체크가 필요없는 경우
private float checkInterval = 0.5f;
private float lastCheckTime;

private void Update()
{
    if (Time.time - lastCheckTime >= checkInterval)
    {
        PerformExpensiveCheck();
        lastCheckTime = Time.time;
    }
}
```

## 주석 작성 가이드

```csharp
/// <summary>
/// 플레이어에게 데미지를 입히고 UI를 업데이트합니다.
/// </summary>
/// <param name="damage">입힐 데미지 양</param>
/// <returns>플레이어가 살아있으면 true, 사망하면 false</returns>
public bool TakeDamage(int damage)
{
    // 체력 감소
    currentHealth -= damage;

    // UI 업데이트
    UpdateHealthUI();

    // 사망 체크
    if (currentHealth <= 0)
    {
        Die();
        return false;
    }

    return true;
}
```

## Unity 2D 특화 팁

### 레이어 및 태그 설정
- Player
- Enemy
- Ground
- Item
- UI
- Projectile

### 2D 물리 설정
```csharp
// Rigidbody2D 설정 예시
rb.bodyType = RigidbodyType2D.Dynamic;
rb.collisionDetectionMode = CollisionDetectionMode2D.Continuous;
rb.constraints = RigidbodyConstraints2D.FreezeRotation;
```

### 스프라이트 정렬
- Sorting Layer 활용
  - Background
  - Ground
  - Items
  - Characters
  - Effects
  - UI

### Input System
```csharp
// New Input System 사용 권장
using UnityEngine.InputSystem;

public class PlayerInput : MonoBehaviour
{
    private PlayerControls controls;

    private void Awake()
    {
        controls = new PlayerControls();
    }

    private void OnEnable()
    {
        controls.Enable();
        controls.Player.Jump.performed += OnJump;
    }

    private void OnDisable()
    {
        controls.Player.Jump.performed -= OnJump;
        controls.Disable();
    }

    private void OnJump(InputAction.CallbackContext context)
    {
        // Jump logic
    }
}
```

## 디버깅 팁

```csharp
// 조건부 컴파일
#if UNITY_EDITOR
    [SerializeField] private bool showDebugInfo;

    private void OnDrawGizmos()
    {
        if (showDebugInfo)
        {
            Gizmos.color = Color.red;
            Gizmos.DrawWireSphere(transform.position, attackRange);
        }
    }
#endif

// 로그 래퍼
public static class GameLogger
{
    [System.Diagnostics.Conditional("UNITY_EDITOR")]
    public static void Log(string message)
    {
        Debug.Log($"[Game] {message}");
    }

    [System.Diagnostics.Conditional("UNITY_EDITOR")]
    public static void LogWarning(string message)
    {
        Debug.LogWarning($"[Game] {message}");
    }
}
```

## 참고사항

- 항상 ScriptableObject를 활용하여 데이터와 로직 분리
- 이벤트 기반 아키텍처로 컴포넌트 간 결합도 낮추기
- Prefab Variant 활용하여 재사용성 높이기
- Addressables 시스템 고려 (대규모 프로젝트)
- 주기적으로 프로파일러로 성능 체크
